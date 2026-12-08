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

# 