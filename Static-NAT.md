## Static NAT
Static NAT is used to translate a private IP address into a public address using IP masquerade.
***
## Static NAT setup
**Router 1 (Border)**
1. enable
2. config t
3. hostname R1
4. interface fastethernet 0/0
5. ip address 10.10.10.10 255.0.0.0
6. no shut
7. exit
8. interface serial 0/0/0
9. ip address 20.20.20.20 255.0.0.0
10. no shut
11. exit

**Router 2 (External)**
1. enable
2. config t
3. hostname R2
4. interface fastethernet 0/0
5. ip address 30.30.30.30 255.0.0.0
6. no shut
7. exit
8. interface serial 0/0/0
9.ip address 20.20.20.30 255.0.0.0
10.bandwidth 64
11. no shut
12. exit
***
## Setting Up Routing
1. On R1, type in config mode: ip route 30.0.0.0 255.0.0.0 20.20.20.30
2. On R2, type in config mode ip route 50.0.0.0 255.0.0.0 20.20.20.20
***
## Inside/Outside Static NAT
1. On R1, type in interface fastEthernet 0/0
2. ip nat inside
3. exit
4. interface serial 0/0/0
5. ip nat outside
6. exit
7. ip nat inside source static 10.10.10.1 50.50.50.50

