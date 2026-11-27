# Networking Fundamentals

## Introduction
Computer networking allows devices to communicate and exchange information. Networking is important in DevOps because servers, applications, and cloud infrastructure depend on network communication.

## IP Addresses
- IP Address - A unique numerical address used to identify a device on a network.
- IPv4 - Uses a 32-bit address.
- IPv6 - Uses a 128-bit address.
- Public IP - Used for communication over the public internet.
- Private IP - Used within private networks.

## DNS
DNS stands for Domain Name System. It translates domain names into IP addresses.

Example:
- google.com is a domain name.
- DNS helps resolve it to an IP address.

## Common Ports
- Port 22 - SSH
- Port 53 - DNS
- Port 80 - HTTP
- Port 443 - HTTPS
- Port 3306 - MySQL

## Network Commands
- `ip addr` - Displays network interfaces and IP addresses.
- `ip route` - Displays routing information.
- `ping` - Tests network connectivity.
- `nslookup` - Checks DNS resolution.
- `ss -tuln` - Displays listening ports.
- `nc` - Tests network connections.

## Important Concepts
- Localhost - Refers to the current computer (127.0.0.1).
- TCP - Provides reliable communication between devices.
- UDP - Provides connectionless communication.
- SSH - Allows secure remote access to another computer.
- Router - Connects different networks.
- Default Gateway - Forwards traffic to other networks when needed.

## Why Networking Matters in DevOps
Networking helps DevOps engineers configure servers, troubleshoot connectivity issues, manage cloud infrastructure, and understand how applications communicate with each other.