In this lab, we explored the Dynamic Host Configuration Protocol (DHCP) by setting up and configuring a DHCP server on Rocky Linux 8.6. The objective was to install the DHCP service, configure it appropriately, manage firewall settings, and analyze DHCP traffic using Wireshark. Additionally, we documented and verified the DHCP lease assignments, modified lease times, and examined DHCP-related packets in a networked environment.

Configuring the DHCP Server
To begin, we accessed dhcp01.yourname.local via SSH from AD01, using either PuTTY or PowerShell SSH. After successfully logging in, we installed the DHCP service using the yum package manager and configured the DHCP settings by modifying the /etc/dhcp/dhcpd.conf file. We carefully edited the configuration file to define the domain name, specify the IP address range, set lease times, and assign a gateway. After saving the changes, we started the DHCP service with systemctl start dhcpd and ensured it was enabled at boot to prevent service disruptions after a reboot.

Firewall Configuration
The default firewall settings in Rocky Linux restrict incoming DHCP requests. To allow DHCP traffic, we used firewall-cmd to add the necessary rules and ensured they persisted across reboots by including the --permanent flag. After applying the changes, we reloaded the firewall and verified that the DHCP service was listed among the active rules.

Verifying DHCP Assignment on WKS01
Once the DHCP server was active, we reconfigured WKS01 to obtain an IP address dynamically. Running ipconfig /all on WKS01 confirmed that the DHCP server at 10.0.5.3 assigned an IP address from the defined scope. A screenshot of this output was taken as part of the lab deliverables.

Analyzing DHCP Logs
To verify that WKS01 successfully obtained an IP address, we examined the DHCP logs on dhcp01 using the following command:

sudo cat /var/log/messages | grep wks01-yourname

The logs contained entries showing the DHCP discovery, offer, request, and acknowledgment (DORA) process. A screenshot was captured to document the IP assignment, workstation name, and associated MAC address.

Wireshark Analysis of DHCP Traffic
To further analyze DHCP traffic, we launched a Wireshark capture session on WKS01 while releasing and renewing the DHCP lease using:

ipconfig /release
ipconfig /renew

We applied a filter to display UDP traffic on ports 67 and 68, revealing the four key DHCP messages: Discover, Offer, Request, and Acknowledgment. The captured packets provided insight into the communication between the DHCP client and server, and a screenshot was taken to document these interactions.

Modifying DHCP Lease Time
To customize the lease duration, we edited the DHCP configuration file and set the default lease time to 1 hour and the maximum lease time to 4 hours:

default-lease-time 3600;
max-lease-time 14400;

After saving the changes, we restarted the DHCP service to apply the new settings. Verifying the updated lease time in the logs confirmed that the changes were successfully implemented, and a screenshot was taken as proof.

Beyond the core objectives, we explored three additional DHCP-related topics. First, we investigated DHCP relay agents, which forward DHCP requests across different subnets, ensuring seamless network-wide IP assignments. Second, we examined DHCP options, which allow administrators to configure additional parameters like default gateway and DNS servers. Lastly, we analyzed the lease renewal process, in which clients periodically request a lease extension before expiration. Using Wireshark, we captured relevant packets illustrating these processes and documented our findings with corresponding screenshots.

Conclusion
This lab provided hands-on experience in configuring, managing, and analyzing DHCP services in a real-world networking environment. By setting up DHCP, troubleshooting issues, securing the firewall, and analyzing traffic with Wireshark, we gained valuable insights into how automatic IP assignment functions within a network. The deliverables, including screenshots and log entries, demonstrated successful DHCP configuration and analysis.

