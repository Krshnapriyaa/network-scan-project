Local Network Port Scan Analysis
This repository contains the artifacts and results of a basic security scan performed on a local network. The purpose of this scan was to identify active hosts and discover any open ports that could represent potential security vulnerabilities.

Scan Details:
Target Network: 192.168.1.0/24
Scan Type: TCP SYN Scan (-sS)
Timing Template: Aggressive (-T4)
Port Range: All TCP ports (-p-)

Tools Used:
Nmap: The primary tool used to execute the port scan.
Wireshark: Used to capture the network traffic generated during the scan for later analysis.

Repository Contents:
task1.pcapng: A packet capture file containing the raw network traffic from the scan. This can be opened with Wireshark for in-depth analysis of the packets exchanged.
Screenshot 2025-09-22 211813.png: A screenshot showing the exact Nmap command used for the scan and the resulting output, which lists the discovered hosts and their open ports.
README.md: This file, providing an overview of the project.

Summary of Findings:
The scan identified four active hosts on the 192.168.1.0/24 network. Open ports were discovered on three of these devices, hosting a variety of services, including:
DNS (port 53)
HTTP (port 80) and HTTPS (port 443)
Windows Networking Services (ports 135, 139, 445)

How to Use:
You can use the files in this repository to:
Analyze the Scan Results: Open the screenshot to quickly view the Nmap output.
Perform a Deeper Dive: Load the task1.pcapng file into Wireshark to inspect individual packets and the communication between the scanning machine and the target hosts.
Replicate the Scan: Use the command from the screenshot to perform a similar scan on your own network (with proper authorization).
