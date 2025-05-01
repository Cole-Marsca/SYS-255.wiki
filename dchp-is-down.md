


Following the critical failure and theft of the original DHCP server (dhcp01), domain workstations such as wks-assessment were no longer able to obtain IP addresses, resulting in an inability to authenticate to the domain. Alice, the CIO, requested immediate restoration of DHCP services, with full functionality identical to the previous server. To resolve this, the DHCP role was installed and configured on the Windows member server FS01.


The DHCP server role and its management tools were installed using PowerShell: Install-WindowsFeature -Name DHCP -IncludeManagementTools. After installation, FS01 was authorized in Active Directory to operate as a DHCP server. The DHCP scope was then recreated to match the original configuration, including IP address range, subnet mask, default gateway, DNS server, and lease duration. A reservation was also created for wks-assessment to ensure consistent testing. Firewall rules were verified to ensure DHCP traffic was allowed.

Once the scope was activated, wks-assessment was restarted, and it successfully obtained an IP lease from FS01. The ipconfig /all output on wks-assessment confirmed it received an IP from FS01 with the expected network parameters. Additionally, a screenshot of the DHCP lease from the DHCP Management Console confirmed that wks-assessment appeared in the active lease list.

The issue has been fully resolved. DHCP functionality is restored, and FS01 is now serving as the DHCP server with the same configuration as the stolen server.




















