4 types of managed load balancers

* Classic load balancer  (V1 - old generation) 200 - CLB **Deprecated**
  * HTTP, HTTPS, TCP, SSL (secure TCP)
* Application Load balancer (V2 - new generation) - 2016- ALB
  * HTTP, HTTPs, WebSocket
* NetWork Load Balancer ( v2-  new gen) - 2017 - NLB
  * TCP, TLS(secure TCP), UDP
* Gateway Load Balancer - 2020 - GWLB
  * Operates at layer 3 (Network layer) - IP Protocol

_Some load balancers can be setup as **internal**(private) or **external** (public) ELBs_