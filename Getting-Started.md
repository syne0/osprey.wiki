# Installing Osprey
You can install Osprey in two ways:
1. Open up a PowerShell terminal and type the command `Install-Module -Name Osprey` and follow the prompts to install.
2. Download the installation script install.ps1 from the [GitHub repository](https://github.com/syne0/osprey/tree/master) and run it.*

\*If installing with an administrative session, install as normal. If installing not as an admin, add the switch `-Scope CurrentUser`.

# Prerequisite Modules
Osprey requires the following modules be installed. Installing Osprey using the Install-Module command will automatically install the prerequisites. If not, you need to use Install-Module and install the following modules:

* PSFramework (minimum version 1.9.310)
* PSAppInsights (min. vers. 0.9.6)
* ExchangeOnlineManagement (min. vers. 3.4.0)
* Microsoft.Graph.Authentication (min. vers. 2.19.0)
* Microsoft.Graph.Identity.DirectoryManagement (min. vers. 2.19.0)
* Microsoft.Graph.Applications (min. vers. 2.19.0)
* Microsoft.Graph.Authentication (min. vers. 2.19.0)
* Microsoft.Graph.Users (min. vers. 2.19.0)

