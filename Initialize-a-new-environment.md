# About
The idea is to store a minimal amount of secrets in a GitHub environment. Main reason is they can only be created manually, this goes against my goal to automate as much as possible. I will only store the necessary to connect using OpenID Connect (tenant ID, subscription ID, client ID) and the key vault name (so I can write and read other secrets from workflows).

# Initialize a new environment
The `initialize_environment.sh` script is designed to automate the setup of a GitHub repository environment to be used from GitHub Actions. It ensures that the necessary service principal is created and it write necessary GitHub secrets are saved in the environment to enable secure and seamless CI/CD workflows.

## Prerequisites
- Azure CLI installed and authenticated (`az login`).
- GitHub CLI (`gh`) installed and authenticated (`gh auth login`).
- [`jq`](https://jqlang.org/download/).
- Azure roles: `Contributor` and `User Access Administrator`.

## Usage
1. Clone the GitHub repository on your workstation
   ```bash
   git clone https://github.com/lfarci/loganfarci.com.git
   ```
1. Change your working directory
   ```bash
   cd loganfarci.com
   ```
1. Authenticate to Azure
   ```bash
   az login --use-device-code
   ```
1. Authenticate to GitHub
   ```bash
   gh auth login
   ```
1. Run the script
   ```bash
   scripts/initialize_environment.sh --environment Production
   ```

## Postconditions
### Entra ID
The script creates an app registration and the associated service principal named using the following pattern `gha-<lowercase environment>-sp`. The service principal is created with the `Contributor` on the subscription level and the `Key Vault Secrets Officer` role on the Key Vault scope.
 
### Azure
A management resource group and a Key Vault are created.

### GitHub
A new environment is created in the GitHub repository, it's named after the environment given by the operator. The following secrets are created in the environment:
- `AZURE_CLIENT_ID`
- `AZURE_SUBSCRIPTION_ID`
- `AZURE_TENANT_ID`
- `AZURE_KEY_VAULT_NAME`

# Create a Key Vault 

# Environment
| Name | Description |
| ---- | ----------- |
| `ARM_CLIENT_ID` | |
| `ARM_TENANT_ID` | |
| `ARM_SUBSCRIPTION_ID` | |
| `SUBSCRIPTION_ID` | | 
| `STORAGE_ACCOUNT_NAME`| |
| `CONTAINER_NAME` | |
| `BLOB_NAME`| |
| `ACCESS_KEY` | |
