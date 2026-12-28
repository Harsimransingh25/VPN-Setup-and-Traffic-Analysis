# VPN Setup and Traffic Analysis

## Project Overview
This project demonstrates the implementation of a secure Virtual Private Network (VPN) using OpenVPN on Ubuntu virtual machines.

The project establishes secure communication between a VPN server and a VPN client using certificate-based authentication.

## Objectives
- Set up an OpenVPN server on Ubuntu.
- Configure an OpenVPN client.
- Generate certificates for secure authentication.
- Establish an encrypted VPN connection.
- Verify connectivity through the VPN tunnel.
- Understand basic VPN traffic flow.

## Technologies Used
- Ubuntu Linux
- Oracle VirtualBox
- OpenVPN
- Easy-RSA
- UDP Protocol
- Virtual Network Adapter

## Network Configuration

| Component | Configuration |
|---|---|
| VPN Server | Ubuntu |
| VPN Client | Ubuntu |
| VPN Protocol | UDP |
| VPN Port | 1194 |
| VPN Network | 10.8.0.0/24 |
| Server Tunnel IP | 10.8.0.1 |
| Server Host-only IP | 192.168.56.101 |

## Implementation Steps
1. Installed and configured Ubuntu virtual machines.
2. Installed OpenVPN and Easy-RSA.
3. Created a Certificate Authority (CA).
4. Generated server and client certificates.
5. Configured the OpenVPN server.
6. Configured the OpenVPN client.
7. Established the VPN connection.
8. Tested connectivity between the client and server.

## Testing and Results
The VPN connection was successfully established.

The client displayed the message:

`Initialization Sequence Completed`

Connectivity was verified by pinging the VPN server tunnel IP address:

`ping -c 4 10.8.0.1`

The test completed with 0% packet loss.

## Screenshots
Project implementation and testing screenshots are available in the `screenshots` folder.

## Project Report
The detailed project report is available in the `documentation` folder.

## Conclusion
This project demonstrates how OpenVPN creates a secure communication tunnel between a server and a client. It helped in understanding VPN configuration, certificate-based authentication, encrypted communication, and network connectivity testing.

## Developed By
**Name:** Harsimran Singh  
**Branch:** Cybersecurity
