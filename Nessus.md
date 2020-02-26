## Setup
Go to https://www.tenable.com/products/nessus-home and register for activation code
* Login to Nessus on localhost:8834
* Use Host-Only networking

## Scan Setup
* Go to Policies - New - Advanced Scan
* Name scan
* Click on Discovery
  * Host Discovery: Uncheck "Test the localhost"
  * Port Scanning and Service Discovery: Review Options
* Click Assessment and review options
* Click plugins - Disable all "Local Security Checks"
* Save policy
* Go to scans and select one
* Add host-only network as the target
* Name scan
* Launch
* View results