**Nmap -sC [IP HERE]** - Performs a script scan using the default set of scripts. It is equivalent to --script=defaul
***
**Nmap -Pn -sC --script vuln [IP HERE]** - A script scan without host discovery or a port scan. All hosts are assumed up and only host scripts are eligible to run.
***
**Nmap --script external [IP HERE]** - Scripts in this category may send data to a third-party database or another network resource.