# Basic Network Scanning with Nmap

## Objective
The objective of this task is to perform a basic network scan using Nmap to identify open ports and running services on a local machine.

## Tool Used
- Nmap

## Target
- Localhost (127.0.0.1)

## Scan Command Used
nmap -sV 127.0.0.1

## Findings
- Port 22 (SSH) was found to be open.
- The SSH service allows secure remote login.

## Security Significance
An open SSH port can be a potential attack vector if weak passwords are used. It is recommended to use strong passwords, disable root login, and use key-based authentication.

## Conclusion
This scan helped identify active services and understand the importance of monitoring open ports to maintain system security.

