[DNSRecon](https://tools.kali.org/information-gathering/dnsrecon) provides information regarding DNS servers that can uncover the network infrastructure of an organization.
***
Examples:
* **dnsrecon -d example.com -D /usr/share/wordlists/dnsmap.txt -t std --xml dnsrecon.xml** - Scans a domain while using a dictionary to brute force hostnames and saving the output to a file
* **Dnsrecon -d kivuconsulting.com -a** - Uses a DNS zone transfer during the scan