# Initialize a new environment
The `initialize_environment.sh` script is designed to automate the setup of a GitHub repository environment to be used from GitHub Actions. It ensures that the necessary service principal is created and it write necessary GitHub secrets are saved in the environment to enable secure and seamless CI/CD workflows.

## Prerequisites
- Azure CLI installed and authenticated (`az login`).
- GitHub CLI (`gh`) installed and authenticated (`gh auth login`).
- [`jq`](https://jqlang.org/download/)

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
