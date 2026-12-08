# PCAP Analysis
## Q1
- rapid-fire propbes suggests some kind of DDoS
- scrolled through the pcapng file and find a bunch of red logs to IP address `10.0.2.4`
## Q2
- HTTP request header contains the Host and User-Agent fields
- filter the pcapng to `http.request`
- for the first request from `10.0.2.4`, the User-Agent is from Nmap Scripting Engine, so should be using Nmap to perform the enumeration
## Q3
- SMB Tree Connect is a SMB2 feature, so we filter the pcapng to SMB2
- Looking at the results, we notice the 2 Tree Connect are to the paths `\\10.0.2.15\IPC$` and then `\\10.0.2.15\Documents`
## Q4
- hint suggests that "File uploads over SMB manifest as Write Request operations in the packet capture."
- SMB Write Request is part of SMB2
- Wireshark filters has 'SMB2.write_length'
## Q5
- a `.aspx` file is a webpage content file, so would require some form of request to some server
- filter the pcapng to `http.request`
- there is a GET request for `shell.aspx`, which was the malicious file uploaded by the attacker
- packet 3573 is the request, and packet 3583 completes the HTTP response
- hint suggests "compromised host typically initiates a new outbound connection to the attacker.", so we look for new connections, likely TCP, after packet 3583
- the next SYN is on 10.0.2.4:4443

# Memory Dump Analysis
## Q6
- based on Hint 2, apparently it is a Windows mem dump, not Linux
## Q7
- used Hint 2 again for this question, Hint 1 suggests looking for "specific filesystem locations designed to auto-execute programs at boot or user logon"
- after running the scan, copy it to a text editor, search by substring "\Windows\Start Menu\Programs\Startup"
## Q8
- use the `windows.netscan.NetScan` on the logs, based on Hint 1
- when using `windows.pslist`, filtering for "updatenow.exe" strings, this output:
```Powershell
900     4332    updatenow.exe   0xce0657ddb1c0  3       -       0       True    2024-09-10 06:08:23.000000 UTC  N/A     Disabled
```
suggests PID of 4332.
- using `windows.pslist` again, with `PID` flag, found the source corresponding to PID 4332 is from process `w3wp.exe`. 

# Malware Sample Analysis
## Q9
- Based on AI, there is a `windows.dumpfile` option, and we can apply that to a specific virtual address, and we found the offset from `filescan`, can dump the file and see what happens
- dumpfile got flagged by Windows Defender, need to move to a VM
- tried to objdump `updatenow.exe`, not too eventful for PE binaries
- a quick search shows UPX as a common packer tool, and it is in the `strings` output
## Q10
- did a hash on the executable and threw it into VirusTotal, found the C2 SMTP communications server link
## Q11
- scans by vendors suggested AgentTesla