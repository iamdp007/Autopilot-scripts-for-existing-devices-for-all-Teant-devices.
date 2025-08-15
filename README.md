# Autopilot-scripts-for-existing-devices-for-all-Teant-devices.
# Filename: Export-AutopilotProfiles.ps1
# Description: Connect to Microsoft Graph, fetch Autopilot profiles, and export to JSON.

# 1️⃣ Connect to Microsoft Graph with all required permissions
Connect-MgGraph -Scopes `
    "DeviceManagementServiceConfig.ReadWrite.All",
    "Organization.Read.All",
    "Domain.Read.All"

# 2️⃣ Fetch Autopilot profiles and export to JSON file
$profiles = Get-AutopilotProfile | ConvertTo-AutopilotConfigurationJSON

# Define output path (script's folder)
$outputPath = Join-Path -Path $PSScriptRoot -ChildPath "AutopilotProfiles.json"

# Save to file
$profiles | Out-File -FilePath $outputPath -Encoding utf8

Write-Host "✅ Autopilot profiles exported to: $outputPath" -ForegroundColor Green
