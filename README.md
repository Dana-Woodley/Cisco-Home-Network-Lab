Cisco Home Network & Lab
Project Overview
This project documents the design, configuration, and testing of a segmented home and small-office network using Cisco Packet Tracer.

Network Topology
The following diagram illustrates the current Cisco Packet Tracer network architecture, including VLAN segmentation, routing, firewall protection, and connected devices.
The objective is to develop a segmented home network architecture that supports household devices, business operations, private lab computing, shared infrastructure, guest wireless access, and IoT devices; all secure from each other and from the outside.
<img width="1857" height="665" alt="network topology" src="https://github.com/user-attachments/assets/861d2693-0c61-42e4-b762-07d06d683fe5" />


The network incorporates enterprise networking and cybersecurity principles, including:

VLAN segmentation
Inter-VLAN routing
Access Control Lists (ACLs)
Firewall security policies
DHCP and DNS services
Network-attached storage (NAS)
Network printing
Wireless guest isolation
IPv4 subnetting and address management
The project also serves as a practical cybersecurity and networking portfolio, demonstrating network design, implementation, troubleshooting, and security administration.

Project Status
Active development. Core LAN infrastructure and VLAN segmentation are configured. Firewall security policies have been established, with ISP connectivity and additional testing planned.

Network Architecture
The network uses a segmented architecture designed to separate household, business, private, guest, and IoT traffic.

Core Infrastructure
Router: Cisco 2911
Core Switch: Cisco Catalyst 2960
Firewall: Cisco ASA 5505
Wireless Access Point: AP-PT-AC
Server: Centralized DHCP and DNS
Network Printer: Shared infrastructure
NAS: Centralized network storage
VLAN Configuration
VLAN	Network	Purpose
10	172.16.10.0/24	Home
20	172.16.20.0/24	SOHO/Office
30	172.16.30.0/24	Management
40	172.16.40.0/24	Guest Wireless
50	172.16.50.0/24	Servers and Infrastructure
60	172.16.60.0/24	Private
70	172.16.70.0/24	IoT
Network Design
The Cisco 2911 provides inter-VLAN routing through 802.1Q subinterfaces.

The Catalyst 2960 provides Layer 2 VLAN segmentation.

The ASA 5505 provides perimeter firewall protection, with inbound and outbound ACLs configured.

The DHCP and DNS server, printer, and NAS reside in VLAN 50.

Guest wireless traffic is isolated in VLAN 40.

Smart TVs and other IoT devices are assigned to VLAN 70.

Current Development Status
The internal network is operational, with VLAN routing, DHCP, DNS, and baseline ACL security configured.

The ASA firewall is connected to the router, and its inbound and outbound filtering policies are configured.

ISP connectivity, NAT, and end-to-end Internet access remain under development.

Network Security
VLAN Access Control
Extended ACLs are configured on the Cisco 2911 router to control communication between network segments.

VLAN	Security Policy
10 - Home	Restricted from other user VLANs; shared services permitted
20 - SOHO	Isolated from other user VLANs; shared services permitted
30 - Management	Administrative access to all VLANs
40 - Guest	Internet access and DNS exception only
50 - Server	Hosts shared infrastructure and services
60 - Private	Isolated with specific DNS, printer, and NAS exceptions
70 - IoT	Isolated with a DNS exception
Firewall Security
A Cisco ASA 5505 provides perimeter security.

The firewall has separate inbound and outbound access control policies.

The following destination ports are explicitly blocked:

Port	Protocol	Service
20	TCP	FTP Data
21	TCP	FTP Control
23	TCP	Telnet
25	TCP	SMTP
69	UDP	TFTP
80	TCP	HTTP
110	TCP	POP3
143	TCP	IMAP
161	UDP	SNMP
389	TCP/UDP	LDAP
512	TCP/UDP	Remote Execution / Comsat
HTTPS (TCP 443) is not included in the blocked-port list.

Security Approach
The network follows a segmented security architecture that limits communication between trust zones.

Exceptions are introduced only when specific services require cross-VLAN communication.

Firewall and ACL policies will be reviewed and refined as the network develops.

Network Services
DHCP and DNS
A centralized server, SRV1, provides DHCP and DNS services for the network.

Server Configuration:

Hostname: SRV1
IP Address: 172.16.50.10
VLAN: 50
Default Gateway: 172.16.50.1
DHCP scopes are configured for the operational VLANs. The Cisco 2911 uses DHCP relay to forward client requests to SRV1.

The addressing strategy separates infrastructure, reserved devices, and dynamically assigned clients.

DNS
SRV1 provides internal hostname resolution.

Selected VLANs have DNS-specific ACL exceptions allowing TCP and UDP port 53 while maintaining restrictions on other server resources.

Shared Printer
IP Address: 172.16.50.20
VLAN: 50
Printer access is permitted from:

Home
SOHO
Management
Private
Guest and IoT networks are denied printer access.

Network-Attached Storage
Hostname: NAS1
IP Address: 172.16.50.30
VLAN: 50
Switch Port: Fa0/1
NAS access is permitted from:

Home
SOHO
Management
Private
Guest and IoT networks are denied NAS access.

RAID configuration is planned for the physical NAS. Packet Tracer currently models the NAS using a server device rather than simulating physical RAID.

DHCP Reservation Strategy
The planned production network will use DHCP reservations for network infrastructure and IoT devices.

Packet Tracer uses static IP assignments to represent these future reservations.

Dynamic DHCP addressing is retained for temporary and guest devices.
Validation Status
Internal VLAN isolation has been tested.

Firewall inbound and outbound ACLs have been configured, but end-to-end Internet filtering remains to be tested after ISP connectivity is established.

Network Testing and Validation
Connectivity Testing
Network connectivity was validated using ICMP ping tests in Cisco Packet Tracer.

The following components were successfully tested:

Router-to-switch connectivity
VLAN default gateway connectivity
Inter-VLAN routing
Management access to shared infrastructure
Wireless Guest VLAN connectivity
Printer connectivity
NAS connectivity
Security Testing
Extended ACLs were tested to verify network isolation.

Validated restrictions include:

Private VLAN isolation from other user VLANs
SOHO isolation from unauthorized networks
Home VLAN access restrictions
Guest VLAN isolation
Private VLAN access to approved shared resources
DNS and DHCP Testing
DHCP address assignment was verified for Guest devices.

DNS exceptions were configured for Guest, Private, and IoT networks.

Additional DNS functionality and security testing will continue as the network develops.

Troubleshooting Experience
During implementation, several issues were identified and corrected:

Router-to-switch physical connectivity failure.
Incorrect VLAN switchport assignments.
ACL entries placed after a permit statement.
Wireless router incompatibility with the intended guest-only access point design.
DNS access restrictions caused by VLAN ACLs.
Outstanding Validation
The following testing remains:

ISP connectivity
NAT/PAT functionality
Internet access from each permitted VLAN
Firewall port-filtering verification
Additional service-specific ACL testing

Project Roadmap

Completed
 Design segmented network architecture
 Configure seven VLANs
 Implement inter-VLAN routing
 Configure centralized DHCP and DNS
 Deploy guest-only wireless access
 Configure VLAN access control lists
 Implement DNS and shared-resource exceptions
 Integrate network printer and NAS
 Connect ASA 5505 to Cisco 2911
 Configure inbound and outbound firewall ACLs
 Document project in GitHub

Planned Development
 Connect firewall to simulated ISP
 Configure default routing
 Implement NAT/PAT
 Validate Internet connectivity
 Test firewall port restrictions
 Review infrastructure management security
 Configure network monitoring and logging
 Develop backup and recovery strategy
 Evaluate future network expansion

Long-Term Objectives
The ultimate goal is to translate the validated Packet Tracer design into a functional physical home network and lab.

Future development will emphasize network security, scalability, centralized administration, and practical cybersecurity skills. Features of the lab will include a majority of the network being wired. Devices that do not have the ability to be connected by cabling will be limited to the Guest network. The Guest network will have wired options as well.
