# SOC Foundations Lab

## Project Overview

A personal cybersecurity home lab developed to gain practical experience in IT infrastructure, networking, Linux server administration, security monitoring and incident investigation.

The project follows a hands-on, experimental learning approach, combining theoretical concepts with practical configuration, troubleshooting and security investigations in a controlled virtual environment.

## Technologies Used

- Oracle VirtualBox
- Ubuntu Server 24.04 LTS
- Windows PowerShell
- OpenSSH
- systemd and journalctl
- ED25519 public-key authentication

## Lab Architecture

The environment consists of a Windows host and an Ubuntu Server virtual machine equipped with two virtual network interfaces:

- **NAT:** Provides external network connectivity through a virtual gateway.
- **Host-only:** Provides a private network for communication between the host and the virtual server.

| Component | IP Address |
|---|---|
| Windows host-only adapter | 192.168.56.1 |
| Ubuntu host-only adapter | 192.168.56.101 |
| Ubuntu NAT adapter | 10.0.2.15 |
| Virtual NAT gateway | 10.0.2.2 |

## Practical Exercises

### Networking and Virtualization

- IPv4 addressing, subnet masks and DHCP.
- DNS resolution and network connectivity diagnostics.
- Routing table analysis and network interface selection.
- Virtual machine provisioning and resource allocation.
- NAT and host-only network configuration.
- Host-to-guest ICMP and TCP connectivity verification.

### Linux Server Administration

- Ubuntu Server installation and configuration.
- LVM storage configuration.
- User accounts and administrative privileges.
- Remote server administration using SSH.
- Linux service management and system journal inspection.

### Security Monitoring and Incident Investigation

A controlled SSH password-guessing scenario was simulated within the lab environment to explore authentication logs and basic SOC investigation workflows.

The investigation involved:

- Establishing a baseline of legitimate authentication activity.
- Monitoring authentication events in real time.
- Generating controlled failed login attempts.
- Identifying source IP addresses, targeted accounts and authentication outcomes.
- Reconstructing an incident timeline and assessing potential impact.

### Security Hardening

Following the simulated incident, SSH authentication was strengthened by implementing ED25519 public-key authentication and disabling password-based and keyboard-interactive SSH authentication.

The effectiveness of the configuration was verified through practical connection tests.

| Verification Test | Result |
|---|---|
| Public-key authentication | Successful |
| Password-based authentication | Rejected |
| Effective SSH configuration | Verified |

## Project Evidence

Screenshots documenting the configuration, network diagnostics, authentication events and mitigation verification are available in the `evidence` directory.

## Future Development

- SIEM deployment and integration.
- Automated log collection and analysis.
- Security alert generation and detection rules.
- Additional incident investigation scenarios.
- Further Linux and network administration exercises.
- Integration with future software development projects involving security log analysis.

## Project Status

The initial technical implementation and authentication investigation are complete. Further documentation, knowledge consolidation and lab expansion are planned.

This project is an ongoing personal learning initiative supporting my development in cybersecurity, SOC operations and IT infrastructure.

### Disclaimer
This project was developed with the help of AI tools in an assistance-in-learning role as well as support during troubleshooting and preparing this documentation. All experiments were manually performed.

The objective was to establish a practical foundation in my area of interest as well as identify knowledge gaps that will serve as starting points for future development.
