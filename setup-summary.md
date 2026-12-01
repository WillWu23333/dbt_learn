# Python and dbt setup summary

This guide summarizes the setup completed for the `dbt_Ethereum_project` workspace on Windows using PowerShell and Snowflake.

## 1. Find installed Python versions

Use the Python launcher to list installed interpreters and their paths:

```powershell
py -0p
```

This machine had several Python installs. Calling `python` initially opened the Microsoft Store alias, but the launcher could find the actual interpreters. The project environment ultimately reported Python 3.14.9.

To check a particular interpreter:

```powershell
py -3.14 --version
```

If `python` is not on `PATH`, `py -3.14` can still be used to create the virtual environment.

## 2. Create and activate a project virtual environment

Run these commands from the project folder:

```powershell
Set-Location 'D:\dbt learn\dbt_Ethereum_project'
py -3.14 -m venv .venv
```

PowerShell may block activation scripts. For a temporary, current-terminal-only policy change, run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
.\.venv\Scripts\Activate.ps1
```

The prompt should show `(.venv)`. Check the Python being used:

```powershell
python --version
where.exe python
```

In Command Prompt instead of PowerShell, activation is:

```cmd
.venv\Scripts\activate.bat
```

To leave the environment:

```powershell
deactivate
```

## 3. Install dbt and the Snowflake adapter

With the virtual environment active, install the packages together so pip resolves compatible versions:

```powershell
python -m pip install --upgrade pip
python -m pip install --upgrade dbt-core dbt-snowflake
```

Confirm the installation:

```powershell
dbt --version
```

The successful setup reported dbt Core 1.12.6 and the Snowflake adapter 1.12.4. An earlier install attempt under Python 3.15 failed while building a dependency (`cffi`); the later environment reported Python 3.14.9 and installed successfully.

## 4. Initialize the dbt project and profile

From the workspace/project location, run:

```powershell
dbt init
```

Choose Snowflake and enter the account, user, warehouse, database, schema, role, and thread count requested by the prompts. The project has a `dbt_project.yml`; run later dbt commands from the folder containing that file.

`dbt init` saves the Snowflake connection profile at:

```text
C:\Users\Will Wu\.dbt\profiles.yml
```

Open it from PowerShell with:

```powershell
notepad "$env:USERPROFILE\.dbt\profiles.yml"
```

The profile used these fields (replace values with the ones shown in your own Snowflake connection config):

```yaml
eth:
  target: dev
  outputs:
    dev:
      type: snowflake
      account: YOUR_ACCOUNT_IDENTIFIER
      user: YOUR_SNOWFLAKE_LOGIN
      authenticator: username_password_mfa
      password: "{{ env_var('DBT_ENV_SECRET_SNOWFLAKE_PASSWORD') }}"
      role: ACCOUNTADMIN
      warehouse: COMPUTE_WH
      database: DBT
      schema: DBT_DEFAULTSCHEMA
      threads: 1
```

The `eth` key is the profile name and must match `profile:` in `dbt_project.yml`. Keep YAML indentation consistent. Do not include `https://` or `.snowflakecomputing.com` in `account` unless the Snowflake-generated connection configuration explicitly requires it.

## 5. Configure the password and MFA safely

The initial password login failed because Snowflake required MFA. Browser-based SSO (`authenticator: externalbrowser`) returned a SAML identity-provider error for this personal account.

The enrolled passkey was identified as Windows Hello, but it was rejected for programmatic MFA. Duo was then enrolled as an additional MFA method, and the profile was configured with:

```yaml
authenticator: username_password_mfa
```

Use the Snowflake account password with this authenticator, not the Windows PIN, passkey, or a Duo code in the profile. The MFA prompt can then be approved in Duo.

For PowerShell, set the password in the current terminal without putting it in the profile or a command-history entry:

```powershell
$securePassword = Read-Host 'Snowflake password' -AsSecureString
$env:DBT_ENV_SECRET_SNOWFLAKE_PASSWORD = (New-Object System.Net.NetworkCredential('', $securePassword)).Password
Remove-Variable securePassword
```

This environment variable lasts only for that terminal session. After setting it, run `dbt debug`; you should receive the Duo prompt.

## 6. Validate the connection

From the folder containing `dbt_project.yml`, run:

```powershell
dbt debug
```

Successful checks for the profile and project plus a successful connection test mean the dbt setup and Snowflake authentication are working.

## Credential safety

A Snowflake password was pasted into chat during troubleshooting. If it has not already been changed, rotate it in Snowflake immediately. Do not share passwords, MFA codes, or the complete `profiles.yml`; avoid committing credentials to source control.
