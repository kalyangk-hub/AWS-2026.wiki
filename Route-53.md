Basics# 
## What is DNS ?
* Domain Name System which translates the human friendly hostnames into the machine IP addresses
* DNS uses heirarchial naming convension
* Domain names are create at domain registrar like Amazon Route 53, GoDaddy
* DNS Records:A, AAAA, CNAME, NS, ...
* Zone File: contains DNS records
* Name Server: resolves the DNS queries (Authoritative or Non-Authoritative)
* Top Level Domain(TLD): .com, .us, .in, .gov, .org, ...
* Second Level Domain(SLD): amazon.com, google.com, ..
* Fully Qualified Domain Name(FQDN): http://api.www.example.com
<img width="1119" height="270" alt="image" src="https://github.com/user-attachments/assets/a4f5c138-0268-4b59-83f9-b59802c01e00" />

## R53 - Records Types
* A - maps a hostname to IPv4
* AAAA - maps a hostname to IPv6
* CNAME - maps a hostname to another hostname
** Example: you can't create for CNAME for abc.com, but you can createfor www.abc.com
* NS - Name Servers for the Hosted Zone. These are the DNS names or IP addressess of the servers that can respond to the DNS queries for you hosted zone.

## R53 - Hosted Zones
* A container for records that define how to route traffic the domain and its subdomains
* **Public Hosted Zone** -  contains record that specify how to route traffic on intenet
* **Private Hosted Zone** - contains records that specify how you route traffic within one or more VPCs (private domain names)(intenal)
