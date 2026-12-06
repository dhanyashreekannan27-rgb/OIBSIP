# Oasis Infobyte – Security Analyst Internship
## Task 1: Basic Network Scanning with Nmap

### Objective
Use Nmap to scan an authorised target, identify open ports and services, and perform basic operating-system detection.

### Environment
- Operating system: Windows 10
- Nmap version: 7.993
- Npcap version: 1.90
- Target: `127.0.0.1` (localhost — this computer)

### Commands performed
```powershell
nmap 127.0.0.1
nmap -sV 127.0.0.1
nmap -O 127.0.0.1
```

### Findings
The basic scan reported the host as up and identified these open TCP ports:

| Port | Detected service | Notes |
|---|---|---|
| 135/tcp | msrpc | Windows RPC |
| 445/tcp | microsoft-ds | Commonly associated with SMB |
| 5357/tcp | wsdapi | Web Services for Devices |

The basic scan reported 997 closed TCP ports.

The service-detection output identified Microsoft Windows RPC on port 135, Microsoft-DS on port 445 (version not identified), and WSDAPI on port 5357. The OS-detection output indicated a general-purpose device and estimated Microsoft Windows 10 (reported range: 1809–21H2), with network distance 0 hops.

### Security observations
- **135/tcp (MSRPC):** Restrict RPC access to trusted networks and disable unnecessary services.
- **445/tcp (Microsoft-DS/SMB):** Restrict SMB to trusted networks; keep Windows and SMB configuration updated.
- **5357/tcp (WSDAPI):** Disable or restrict device-discovery functionality if it is not required.

An open port alone does not prove that a vulnerability exists. These scans identify exposed services; further configuration review and vulnerability assessment would be needed to confirm weaknesses.

### Conclusion
Nmap successfully scanned the local Windows host. Three open TCP ports were identified: 135, 445, and 5357. OS detection estimated Microsoft Windows 10. Only the user's own computer (`127.0.0.1`) was scanned.

### Evidence
The `Screenshots` folder is reserved for original screenshots of the three PowerShell scans. No original screenshot files were available in the chat attachment data when this package was prepared. Add the actual screenshots before final submission; do not present reconstructed images as original evidence.
