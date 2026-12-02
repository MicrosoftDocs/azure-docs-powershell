---
title: Configuration management
description: Learn how to manage Azure PowerShell preview configuration settings, including keys, environment variables, and file locations.
ms.date: 12/02/2026
---

# Configuration management

The Azure PowerShell preview stores user-scope configuration in a global JSON file.

Configuration follows strict precedence: **command args > environment variables > global config > defaults**.

## Valid configuration keys

| Key                                           | Type   | Default            | Notes                                                                                                                                                                                                                                                                   |
| --------------------------------------------- | ------ | ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `core.logging.level`                          | string | `warn`             | Log level: `debug`, `info`, `warn`, `error`. Diagnostics (`warn`/`info`/`verbose`/`debug`) are written to **stderr**; command results stay on stdout.                                                                                                                   |
| `core.http.maxRetries`                        | int    | `3`                | Max HTTP request retries                                                                                                                                                                                                                                                |
| `core.http.maxRetriesFor429`                  | int    | `5`                | Max retries for 429 (rate limit) responses                                                                                                                                                                                                                              |
| `core.engine.extensionIndexCacheSize`         | int    | `512`              | LFU cache capacity for extension index (entry count)                                                                                                                                                                                                                    |
| `assemblyLoading.versionedInstallationDir`    | string | (system)           | Versioned assembly installation directory                                                                                                                                                                                                                               |
| `assemblyLoading.builtinInstallationDir`      | string | (system)           | Built-in assembly directory                                                                                                                                                                                                                                             |
| `assemblyLoading.extensionFolderPrefix`       | string | (see notes)        | Extension assembly folder prefix; `Microsoft.Azure.Azclips.Extensions.` (DEBUG), empty (Release)                                                                                                                                                                        |
| `telemetry.enabled`                           | bool   | `true`             | Enable telemetry                                                                                                                                                                                                                                                        |
| `extensions.resources.arm.apiVersionOverride` | string | (empty)            | Override ARM API version                                                                                                                                                                                                                                                |
| `clients.powershell.output.format`            | string | `object`           | PowerShell output format: `object`, `json`, `table`                                                                                                                                                                                                                     |
| `defaults.group`                              | string | (empty)            | Default resource group                                                                                                                                                                                                                                                  |
| `defaults.location`                           | string | (empty)            | Default location                                                                                                                                                                                                                                                        |
| `defaults.web`                                | string | (empty)            | Default web app name                                                                                                                                                                                                                                                    |
| `defaults.vm`                                 | string | (empty)            | Default VM name                                                                                                                                                                                                                                                         |
| `defaults.vmss`                               | string | (empty)            | Default VMSS name                                                                                                                                                                                                                                                       |
| `defaults.acr`                                | string | (empty)            | Default ACR name                                                                                                                                                                                                                                                        |

## PowerShell usage

### Load the preview

The configuration cmdlets are part of the Azure PowerShell preview. In a fresh PowerShell 7.6 or later session, explicitly import the preview so that classic Az modules don't load by accident. For more information, see [Install the Azure PowerShell preview](install-azure-powershell.md#verify).

### Get configuration values or sections

```powershell
Get-AzConfig -Key core.logging.level

Get-AzConfig -Key core.logging.level | ConvertTo-Json -Depth 10

# Retrieve a section
Get-AzConfig -Key core

# Retrieve a subsection as JSON
Get-AzConfig -Key core.logging | ConvertTo-Json -Depth 10

# Retrieve a section as JSON
Get-AzConfig -Key core | ConvertTo-Json -Depth 10
```

### Set a configuration value

```powershell
# Set a key (will prompt for confirmation)
Set-AzConfig -Key core.logging.level -Value debug

# Set with force (allows unknown keys)
Set-AzConfig -Key core.logging.level -Value debug -Force
```

### List all configuration

```powershell
# List all effective values, including defaults for unset keys
Get-AzConfig

# List only values configured in the file or environment
Get-AzConfig -ConfiguredOnly

# Output as JSON
Get-AzConfig | ConvertTo-Json -Depth 10
```

Environment variables override the configuration file, which overrides built-in defaults.
`-ConfiguredOnly` omits default-sourced entries, including only values configured in the
file or environment, even when those values equal their defaults.

### Delete a configuration value

```powershell
# Delete a key (will prompt for confirmation)
Remove-AzConfig -Key core.logging.level

# Delete with force (allows unknown keys)
Remove-AzConfig -Key core.logging.level -Force
```

### View schema information

```powershell
# List all valid configuration keys
Get-AzConfigInfo

# Output only key names
Get-AzConfigInfo -KeysOnly
```

## Environment variable mappings

You can override configuration using environment variables:

| Environment Variable                                                | Maps to                      |
| ------------------------------------------------------------------- | ---------------------------- |
| `PS_HTTP_MAX_RETRIES` / `AZURE_PS_HTTP_MAX_RETRIES`                 | `core.http.maxRetries`       |
| `PS_HTTP_MAX_RETRIES_FOR_429` / `AZURE_PS_HTTP_MAX_RETRIES_FOR_429` | `core.http.maxRetriesFor429` |

## Configuration file location

Configuration is stored at:

- **Windows**: `%USERPROFILE%\.azclips\config.json`
- **Linux/macOS**: `$HOME/.azclips/config.json`

## Examples

### Workflow: Enable debug logging

```powershell
Set-AzConfig -Key core.logging.level -Value debug -Force
Get-AzConfig -Key core.logging.level
```

### Workflow: Check all settings with defaults

```powershell
Get-AzConfig
```

### Workflow: Reset to defaults

```powershell
# Delete file settings that aren't shadowed by environment overrides
Get-AzConfig -ConfiguredOnly | Where-Object Source -eq 'global config' | ForEach-Object {
  Remove-AzConfig -Key $_.Key -Force
}
```

Unset mapped environment variables first to also reset file settings they shadow.
