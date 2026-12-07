# Troubleshooting Guide - Overview

> This guide covers common issues when deploying and running the Azure AI Shopping demo. No Azure deployment was performed during the December 2026 documentation review.

<details markdown="1">
<summary><b>Table of Content</b> (Click to expand)</summary>

- [Python Not Found](#python-not-found)
- [Virtual Environment Creation Failed](#virtual-environment-creation-failed)
- [Package Installation Failed](#package-installation-failed)
- [Not Logged into Azure CLI](#not-logged-into-azure-cli)
- [AAD Authentication Failed](#aad-authentication-failed)
- [Local Authorization Disabled Error](#local-authorization-disabled-error)
- [Connection Timeout](#connection-timeout)
- [CSV File Not Found](#csv-file-not-found)
- [CSV Parsing Error](#csv-parsing-error)
- [Environment File Missing](#environment-file-missing)
- [Failed to Authenticate to Cosmos DB](#failed-to-authenticate-to-cosmos-db)
- [Resource Already Exists](#resource-already-exists)
- [Insufficient Permissions](#insufficient-permissions)
- [Provider Configuration Error](#provider-configuration-error)
- [State Lock Error](#state-lock-error)
- [Enable Verbose Logging](#enable-verbose-logging)
- [Check Azure Service Health](#check-azure-service-health)
- [Clean Up and Retry](#clean-up-and-retry)
- [Still Having Issues?](#still-having-issues)

</details>

## Python Not Found

```
ERROR: Python is not installed or not in PATH
```

**Solution**:

- The container uses Python 3.11; install a compatible Python version from <https://www.python.org/downloads/>
- Ensure Python is added to your system PATH during installation
- Verify installation: `python --version`

## Virtual Environment Creation Failed

```
ERROR: Failed to create virtual environment
```

**Solution**:

- Ensure you have write permissions to the `src` directory
- Try deleting existing `venv` folder: `Remove-Item -Recurse -Force venv`
- Check if `python -m venv` works manually: `python -m venv test_venv`
- On Windows, ensure your execution policy allows script execution

## Package Installation Failed

```
ERROR: Could not install packages due to an OSError
```

**Solution**:

- Update pip: `python -m pip install --upgrade pip`
- Clear pip cache: `pip cache purge`
- Try installing with `--no-cache-dir`: `pip install --no-cache-dir -r requirements.txt`
- For Windows + pandas issues, use pre-built wheels by ensuring `pandas>=2.2.2` in requirements.txt

## Not Logged into Azure CLI

```
ERROR: Please run 'az login' to setup account
```

**Solution**:

```powershell
# Login to Azure CLI
az login

# Verify you're logged in with the correct account
az account show

# If needed, set the correct subscription
az account set --subscription <subscription-id>
```

## AAD Authentication Failed

```
DefaultAzureCredential failed to retrieve a token
```

**Solution**:

1. Ensure you're logged into Azure CLI: `az login`
2. Check your account has proper permissions
3. Verify the resource exists and you have access
4. Try clearing Azure credentials cache: `az account clear` then `az login` again

## Local Authorization Disabled Error

```
ERROR: Local Authorization is disabled. Use an AAD token to authorize all requests.
```

> This error occurs when Cosmos DB requires Azure Active Directory (AAD) authentication instead of key-based authentication.

**Common Causes and Solutions**:

- Not logged into Azure CLI

```powershell
# Login to Azure CLI
az login

# Verify you're logged in with the correct account
az account show

# If needed, set the correct subscription
az account set --subscription <subscription-id>
```

> After logging in, try running the script again.

- Public Network Access Disabled

> Check the approved network path, private DNS and firewall rules. Do not enable
> access from all networks as a generic troubleshooting step.

- Insufficient Permissions: Your Azure account needs appropriate role assignments on the Cosmos DB account.

**Required roles**:

- `Cosmos DB Built-in Data Contributor` can provide SQL data-plane read/write access when appropriately scoped.
- Azure Resource Manager `Contributor` at the resource group level alone does not grant Cosmos DB SQL data-plane access.

Assign only the required data-plane role and scope after checking the
[Cosmos DB RBAC documentation](https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-setup-rbac).

## Connection Timeout

```
ERROR: Request timeout
```

**Solution**:

- Check your network connection
- Verify Cosmos DB firewall settings allow your IP address
- Confirm the approved private or restricted public network path is reachable
- Check if Azure services are experiencing outages: <https://status.azure.com/>

## CSV File Not Found

```
WARNING: CSV data file not found at data/updated_product_catalog(in).csv
```

**Solution**: Download or place the product catalog CSV file in the `src/data/` directory:

Verify the file source and expected schema before replacing or downloading it.

## CSV Parsing Error

```
ERROR: Error tokenizing data. C error: Expected X fields, saw Y
```

**Solution**:

- Ensure CSV fields with commas are properly quoted
- Check for special characters or encoding issues
- Verify the CSV has the correct number of columns (6): ProductID, ProductName, ProductCategory, ProductDescription, Price, ImageUrl
- Try opening the CSV in a text editor to check for formatting issues

## Environment File Missing

```
ERROR: .env file not found
```

**Solution**:

Review the configuration and Terraform plan before applying. Protect the generated
file and do not commit credentials.

## Failed to Authenticate to Cosmos DB

```
ERROR: Failed to authenticate to Cosmos DB using DefaultAzureCredential and no valid COSMOS_DB_KEY was provided
```

**Solution**:

- Ensure your `.env` file is properly generated with correct keys
- Run `terraform apply` again if needed
- Check that `COSMOS_DB_ENDPOINT` and `COSMOS_DB_KEY` are set correctly in `.env`
- Check the specific script's configured authentication mode and Cosmos DB data-plane permissions. Avoid exposing keys while troubleshooting.

## Resource Already Exists

```
ERROR: A resource with the ID already exists
```

**Solution**:

- Import the existing resource: `terraform import <resource_type>.<name> <azure_resource_id>`
- Do not destroy and recreate resources as a routine retry; review ownership and impact first
- Check for resources in other resource groups with the same name

## Insufficient Permissions

```
ERROR: The client does not have authorization to perform action
```

**Solution**:

- Verify resource permissions and, where required, permission to create role assignments. Contributor alone cannot create Azure RBAC role assignments.
- Check if specific Azure policies are blocking resource creation
- Contact your Azure administrator to grant necessary permissions

## Provider Configuration Error

```
ERROR: Error configuring the backend "azurerm"
```

**Solution**:

- Verify your Azure credentials are configured: `az login`
- Check that the specified subscription exists and you have access
- Ensure the backend storage account and container exist (if using remote state)

## State Lock Error

```
ERROR: Error acquiring the state lock
```

**Solution**:

```bash
# Force unlock (use with caution)
terraform force-unlock <lock-id>
```

> Only force-unlock if you're certain no other Terraform process is running.

## Enable Verbose Logging

> For more detailed error information:

**Azure CLI**:

```powershell
az <command> --debug
```

**Python Scripts**: Set environment variable before running.

```powershell
$env:AZURE_LOG_LEVEL = "DEBUG"
python pipelines/script.py
```

**App (UI error details)**: Tracebacks can disclose sensitive information. Enable
only in an isolated environment and disable before sharing or production use.

```powershell
$env:A2A_DEBUG = "true"
```

**Terraform**:

```bash
export TF_LOG=DEBUG
terraform plan
```

## Check Azure Service Health

> If experiencing unexpected issues, check [Azure service status](https://status.azure.com/)

## Clean Up and Retry

Identify the failed stage, inspect the plan and logs, and retry only after
understanding the cause. Protect state and logs, which can contain secrets. Never
delete state or destroy resources merely to retry a deployment.

## Still Having Issues?

> If you continue experiencing problems:

1. Check the [GitHub repository issues](https://github.com/Cloud2BR-MSFTLearningHub/Agentic-DevOps-AI-Shopping/issues)
2. Review Azure documentation for specific services
3. Enable detailed logging as described above
4. Collect error messages, logs, and configuration details
5. Redact secrets, personal data and state before creating an issue
