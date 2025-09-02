# Course: SYS-255
* Student Name: Cole
* Lab Date: 9/1/2025
* Lab Title: Virtual Firewall and Windows Client Configuration
# Lab Overview

This lab introduced the foundational setup of a small enterprise network environment using Proxmox, pfSense, and a Windows 10 client. It focused on:

Setting up a virtual firewall (pfSense)

Connecting and configuring a Windows client on a private LAN

Routing traffic to the Internet via the firewall

Verifying connectivity and exploring basic network tools

 Objectives Completed
#  Firewall Setup (fw01)

* Configured 2 network interfaces:

* WAN (connected to class-wide network)

* LAN (private segment for my virtual environment)

* Matched MAC addresses between Proxmox and pfSense for proper interface assignment

* Set static IPs:

* WAN: 10.0.17.1XX/24 (unique per student)

* LAN: 10.0.5.2/24 (shared across students)

* Disabled DHCP on both interfaces

* Used 8.8.8.8 for DNS

* Allowed private IPs on WAN (unchecked "Block RFC1918 networks")

# Windows Client (wks01)

* Joined VM to LAN segment (LAN)

* Renamed hostname to wks01-cole
* Created a new local administrative user

* Set static IP:

* IP: 10.0.5.100

* Subnet: 255.255.255.0

* Gateway: 10.0.5.2 (fw01 LAN IP)

* DNS: 8.8.8.8