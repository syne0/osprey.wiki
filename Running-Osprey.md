The bulk of Osprey can be ran with 3 commands.

# Start-Osprey
Start Osprey initializes the Osprey session. It will automatically prompt you to do the following:
* Consent to the EULA (Should do this once per install. If this is not the behavior, please open an Issue!)
* Connect to Exchange Online and Microsoft Graph PowerShell
* Set the path that you wish Osprey to put files into
* Choose the investigation range

If everything has gone well, Osprey should be initialized and ready to run more commands.

## Reinitialization
If you rerun Start-Osprey in the same PowerShell session, you will be given some options for reinitialization.
This feature is helpful if you need to adjust your investigation time range, or investigate another tenant.

# Get-OspreyTenantInvestigation
After Osprey is initialized, you can run the above command. It will gather various information about the tenant configuration and any recent, notable activity. Here is the information that the default tenant investigation gathers.
* Get-OspreyTenantConfiguration
  - Audit Log configuration, organization configuration, transport configuration, domains, transport rules
* Get-OspreyTenantEDiscoveryDetails
* Get-OspreyTenant