# Proxmox-Enviroment
“A virtualized cybersecurity homelab built using Proxmox, OPNsense, Kali Linux, and Ubuntu
fully virtualized homelab built using Proxmox VE, OPNsense, Kali Linux, and Ubuntu, designed for hands-on cybersecurity practice, firewall configuration, and network simulation.

⚙️ Components


Component	   /                 Role	                /    Network	                                 /   Description


Proxmox VE (Host)	   / Virtualization platform	           / 192.168.1.x	                  /  Runs all VMs. Two bridges: vmbr0 (WAN) and vmbr1 (LAN).

OPNsense Firewall VM   / Gateway / Firewall / DHCP / DNS	    /WAN: 192.168.1.x LAN: 192.168.10.1	/Handles routing, NAT, and DNS between internal lab and home network.

Kali Linux VM	        /Offensive testing workstation	    /192.168.10.10	               / For penetration testing and red-team tools.

Ubuntu VM	           / Target / Utility system	             /192.168.10.27                    /For blue-team testing, hosting, and sysadmin practice.


 Installation Summary

 
1. Proxmox Configuration

Installed on Dell OptiPlex 7060 Mini PC.

Created network bridges:

vmbr0 → physical NIC (WAN, connected to home router)

vmbr1 → internal lab (no physical port)

2. OPNsense Setup

Two NICs:

net0 → vmbr0 (WAN, DHCP)

net1 → vmbr1 (LAN, static 192.168.10.1/24)

Enabled DHCP, DNS Resolver, and Automatic NAT.

Verified connectivity via Proxmox console and web GUI (https://192.168.10.1).

3. Kali Linux

Connected to vmbr1.

Initially lacked internet; fixed by:

Reassigning bridge

Enabling Outbound NAT

Setting Google DNS (8.8.8.8) and Cloudflare (1.1.1.1)

Verified DNS and routing.

4. Ubuntu Server

Attached to vmbr1, received DHCP IP 192.168.10.27.

Confirmed full connectivity with ping 8.8.8.8 and ping google.com.

Successfully communicates with Kali (ping 192.168.10.10).

 Troubleshooting Highlights
     Issue	                      Cause	                                                    Fix
Kali no internet	            NIC on wrong bridge (vmbr0)                    	Reassigned to vmbr1 & fixed NAT
OPNsense GUI unreachable	    Wrong interface mapping	                        Reassigned vtnet0 (WAN) / vtnet1 (LAN)
“Server not found”	            Bad DNS forwarding	                            Added manual DNS + disabled WAN override
Console text cutoff	            Proxmox UI size	                                Used “Open in new window” / qm terminal <id>


 Network Topology
🌐 Internet
   │
🏠 Home Router (192.168.1.x)
   │
🔶 Proxmox Host
   ├── vmbr0 (WAN)
   │     └── OPNsense WAN (DHCP)
   │
   └── vmbr1 (LAN)
         ├── OPNsense LAN (192.168.10.1)
         ├── Kali Linux (192.168.10.10)
         └── Ubuntu (192.168.10.27)

🚀 Future Plans

🧱 Windows Server + Active Directory domain

📊 Security Onion / Wazuh for SIEM & monitoring

💣 Metasploitable 2 or DVWA for vulnerability testing

🌐 Ubuntu web app hosting environment

🔒 Suricata IDS/IPS in OPNsense

🧪 WireGuard or OpenVPN for remote lab access

☁️ Cloud integration (Azure/AWS) for hybrid security testing



🧠 Key Takeaways

Learned advanced virtual network segmentation and firewall management.

Practiced routing, DNS, and NAT troubleshooting.

Built a real-world simulation environment for offensive and defensive security.

Foundation ready for future SOC, SIEM, and hybrid lab experiments.
