# Task 1: Scan Your Local Network for Open Ports

## Internship
Elevate Labs – Cyber Security Internship

## Objective
To identify open TCP ports on a device in a local network using Nmap and understand the security implications of exposed network services.

## Tools Used
- Nmap 7.993
- Windows Command Prompt
- GitHub

## Steps Performed

1. Installed Nmap on Windows.
2. Verified the installation using `nmap --version`.
3. Checked network configuration using `ipconfig`.
4. Identified the local device IP address.
5. Performed a TCP connect scan with a fast port scan using Nmap.
6. Saved the scan output in a text file named `scan_results.txt`.
7. Uploaded the scan results and screenshots to GitHub.

## Command Used

```bash
nmap -sT -F 192.168.0.201
```

## Scan Results

The scan identified the following open TCP ports on the scanned device:

| Port | Service | Description |
|---|---|---|
| 135 | MSRPC | Microsoft Remote Procedure Call |
| 139 | NetBIOS-SSN | NetBIOS Session Service |
| 445 | Microsoft-DS | Microsoft SMB file-sharing service |

The scan also reported 97 closed TCP ports.

## Security Analysis

- **Port 135:** Used for Microsoft RPC communication. If unnecessarily exposed, it can increase the attack surface.
- **Port 139:** Used for NetBIOS session services. Unnecessary exposure may create network security risks.
- **Port 445:** Used for SMB file and printer sharing. Weak configurations or unpatched systems may be vulnerable to attacks.

## Security Recommendations

- Disable unnecessary network services.
- Use Windows Firewall to restrict unwanted connections.
- Keep the operating system updated.
- Use strong authentication for file-sharing services.
- Restrict SMB access to trusted networks.

## Conclusion

This task provided practical experience with Nmap and basic network reconnaissance. I learned how to identify open and closed TCP ports, understand the services associated with them, and recognize potential security risks.

The scan was limited to one device on my local network.

## Repository Contents

- `scan_results.txt` – Saved Nmap scan output.
- `screenshots/` – Screenshots showing installation, network configuration, and scan results.
- `README.md` – Project documentation.
