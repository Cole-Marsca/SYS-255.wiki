Tech Journal Entry: Lab 01 - Virtual Firewall and Windows 10 Configuration


Lab Overview
This lab is the initial step in constructing a small enterprise network. The main objectives include setting up a PfSense firewall, configuring a Windows 10 workstation, and ensuring connectivity between the workstation and the internet through the firewall. The environment used is VMware vSphere, which requires configuring network adapters and interfaces for both the firewall and the workstation.

Step-by-Step Breakdown
1. Setting Up PfSense Firewall (fw01):

Powering On and Console Access:

The fw01 VM was powered on, and a web console was accessed for configuration.
Interface Assignment:

Verified MAC addresses in VMware vSphere to ensure correct cabling of network adapters.
Assigned interfaces: WAN (em0) and LAN (em1) based on their MAC addresses.
Configuring IP Addresses:

WAN Interface:
IP Address: [Your Assigned IP Address from Network Assignments]
Subnet Mask: 24 bit
Gateway: 10.0.17.2
DNS: 10.0.17.2
LAN Interface:
IP Address: 10.0.5.2
Subnet Mask: 24 bit
No upstream LAN gateway
No DHCP server enabled
Web Interface Configuration:

Hostname: fw1-yourfirstname
Domain: yourfirstname.local
DNS Servers: Primary - 8.8.8.8, Secondary - 1.1.1.1
Unchecked "Block private networks from entering via WAN"
2. Configuring Windows 10 Workstation (wks01):

Network Configuration:

Ensured the VM's network adapter was set to the LAN segment associated with the PfSense firewall.
Hostname and Computer Name:

Changed hostname to wks01-yourfirstname.
Local Administrator Account:

Created a new local admin account with administrative privileges for future use.
3. Verification and Deliverables:

Deliverable 1:

Screenshot of a successful ping from fw01 to champlain.edu.
Deliverable 2:

Screenshot from PowerShell on wks01 showing output of:
whoami
hostname
ping -n 1 google.com
ipconfig
Deliverable 3:

Screenshot of successful navigation from wks01 to champlain.edu using Chrome, including the Virtual Machine Name banner.
Deliverable 4:

Screenshot of tracert command to champlain.edu, showing hops 1-3.
Deliverable 5:

Reflection on unfamiliar technical terms:
Default Gateway: The default gateway is the IP address of the router that the workstation uses to access networks outside of its local subnet. It is crucial for routing traffic to external networks.
Subnet Mask: This defines the network and host portions of an IP address. It is important for determining the range of IP addresses in a network.
DHCP (Dynamic Host Configuration Protocol): A service that automatically assigns IP addresses to devices on the network, reducing manual configuration effort.
Deliverable 6:

Ensured all deliverables met submission guidelines and were appropriately documented.
Technical Insights
PfSense Configuration: Understanding the separation of WAN and LAN interfaces is critical for establishing network boundaries and routing.
Windows 10 Configuration: Proper network setup and hostname configuration are fundamental for integrating the workstation into the network.
Network Commands: Familiarity with commands like ping, ipconfig, and tracert is essential for troubleshooting and verifying network connectivity.
Challenges and Learnings
Configuring network interfaces and IP addresses correctly was crucial for establishing a functional network environment.
Ensuring that the PfSense firewall settings and the Windows 10 workstation were aligned with the given instructions required careful attention to detail.
This lab provided foundational skills in setting up and configuring network environments, which will be built upon in subsequent labs.