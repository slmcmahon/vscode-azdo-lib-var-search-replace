# Azure DevOps Variable Library Search & Replace

A VS Code extension that searches for `#{variableName}#` tokens in the active editor and replaces them with values from an Azure DevOps Pipeline Variable Group (Library).

## Features

- **Azure Sign-In & PAT Fallback**: Authenticates with Microsoft/Azure AD via VS Code's built-in authentication (no PAT required), with optional Personal Access Token (PAT) fallback
- **Secure Credential Storage**: Personal Access Tokens are stored encrypted using VS Code's SecretStorage API—never in user or workspace settings
- **Interactive Library Picker**: Lists available variable groups for your project along with their variable counts
- **Safe Replacement & Missing Token Reporting**: Unmatched tokens are left untouched in the document and reported in a warning notification and the Output panel
- **Smart Caching**: Caches fetched variable groups in memory (configurable timeout, default 5 minutes) and automatically invalidates the cache when settings change
- **Detailed Logging**: Logs operations, replaced keys, missing keys, and API errors to the **Azure DevOps Variable Library** Output channel

## Requirements

- VS Code `1.95.0` or newer
- Access to an Azure DevOps organization and project (`dev.azure.com`)
- Authentication via one of two methods:
  1. **Azure Sign-In (Preferred)** – Uses your Microsoft/Azure account in VS Code to request an Azure DevOps token; no PAT required.
  2. **Personal Access Token (Optional Fallback)** – If Azure sign-in is unavailable or you prefer a PAT, create one with at least **Variable Groups (Read)** permission.

## Getting Started

### Initial Setup

1. Run **Configure Azure DevOps Credentials** from the Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`), or set your organization and project individually using **Set Azure DevOps Organization** and **Set Azure DevOps Project**.
2. Enter your Azure DevOps organization name (e.g., `mycompany`) and project name (e.g., `MyProject`).
3. When prompted for a Personal Access Token, either paste your PAT or leave it blank to use Azure sign-in.

> You can also run **Search and Replace using Azure DevOps Variable Library** directly—if your organization, project, or authentication is not yet configured, the extension will prompt you.

### Usage

1. Open a file containing tokens in the format `#{variableName}#`.
2. Run **Search and Replace using Azure DevOps Variable Library** from the Command Palette.
3. Select the desired variable group from the Quick Pick list.
4. Matching tokens in the active file are replaced with their values from the selected variable group. Any tokens not found in the library remain unchanged and are listed in a warning notification.

## Commands

- `Search and Replace using Azure DevOps Variable Library` – Fetch variable groups and replace `#{variableName}#` tokens in the active file
- `Configure Azure DevOps Credentials` – Configure organization, project, and optional PAT
- `Set Azure DevOps Organization` – Set or update the Azure DevOps organization
- `Set Azure DevOps Project` – Set or update the Azure DevOps project
- `Reset Azure DevOps Configuration` – Clear organization, project, stored PAT, and cache
- `Clear Azure DevOps Credentials` – Delete only the stored PAT and clear the cache

## Extension Settings

This extension contributes the following settings:

- `azdo-libvar-search-replace.org`: Your Azure DevOps organization name
- `azdo-libvar-search-replace.project`: Your Azure DevOps project name
- `azdo-libvar-search-replace.cacheTimeout`: Cache timeout for fetched variable groups in milliseconds (default: `300000` / 5 minutes)

**Note**: Personal Access Tokens are never stored in settings—they are stored securely using VS Code's SecretStorage API.

## Token Format

Tokens in your files must follow this format:

```text
#{variableName}#
```

Example:

```text
Database: #{DatabaseServer}#
API Key: #{ApiKey}#
```

## Security

- Prefers short-lived Azure AD access tokens via VS Code's authentication API
- When a PAT is used, it is stored encrypted via VS Code's SecretStorage API and never written to workspace or user settings
- Run **Clear Azure DevOps Credentials** to remove a stored PAT, or **Reset Azure DevOps Configuration** to clear all saved settings and credentials

## Troubleshooting

### Common Issues

**"Authentication failed" (401)**
- If using Azure sign-in, verify you are signed into the correct Microsoft/Azure account and that it has access to the Azure DevOps organization
- If using a PAT, verify it is valid and not expired

**"Access denied" (403)**
- Ensure your signed-in account or PAT has **Variable Groups (Read)** permission for the project

**"Organization or project not found" (404)**
- Check the spelling and casing of your organization and project names in settings

**"No variable libraries found"**
- Confirm the configured project contains at least one variable group under Pipelines → Library
- Verify your account or PAT has permission to read variable groups in that project

For detailed logs and error information, open the Output panel (**View → Output**) and select **Azure DevOps Variable Library**.
