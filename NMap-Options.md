### Initial discovery: Nmap -Pn 192.168.4.240/28
***
* _-iL_ - scans a list of targets from a text file
***
* _-sV_ - **Service detection** - detects what services are running on specific ports
***
* _-p_ - **Port ranges** - can be used to specify a port number or alternatively, scan ports 1 through 65535. When scanning a combination of protocols, **T** is used for TCP and **U** is used for UDP
***
* _-O_ - **OS fingerprint** - detects what operating system is being used
* _--osscan-limit_ can be used to save time when scanning
* _--max-os-tries_ has nmap try 4 more times if a fingerprint is not established
***
 
