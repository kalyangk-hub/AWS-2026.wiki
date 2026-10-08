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

## Application Load balancer (V2 - new generation) - 2016- ALB
* Application load balancers is Layer 7 (HTTP)
* Load balancing to multiple HTTP applications across machines that are in the **target groups**
* Load balancing to multiple HTTP applications on the same machine/EC2 instance (ex.containers, ECS)
* Support for HTTP/2 and WebSocket
* Supports redirects (ex. from HTTP to HTTPS)
<img width="1578" height="861" alt="image" src="https://github.com/user-attachments/assets/f52d6811-9641-4253-95d9-a0f7876b4766" />

### ALB Target Groups
* EC2 instances (can be managed by auto scaling group)- HTTP
* ECS tasks (managed by ECS itself) - HTTP
* Lambda functions - HTTP request is translated into a JSON event
* Private IP addresses

* ALB can route to multiple target groups
* **Health checks are at the target group level**
<img width="1578" height="861" alt="image" src="https://github.com/user-attachments/assets/1b2aeb1b-f00c-4cf8-9933-f5ebdc1ad2f7" />


## Network Load Balancer (v2)
* Network Load Balancer (Layer 4) allow to:
  * Forward TCP & UDP traffic to your instances
  * Handle millions of request per second
  * Ultra-low latency
* NLB has one static IP per AZ and supports assigning Elastic IP (helpful for whitelisting specific IP)

<img width="1578" height="861" alt="image" src="https://github.com/user-attachments/assets/2961e82f-c380-42b2-8438-83d6150e9cf3" />
<img width="1578" height="861" alt="image" src="https://github.com/user-attachments/assets/2961e82f-c380-42b2-8438-83d6150e9cf3" />

<img width="1578" height="861" alt="image" src="https://github.com/user-attachments/assets/8fb1ac20-156b-4f1a-bab3-f6bf5e7808b8" />
<img width="1578" height="861" alt="image" src="https://github.com/user-attachments/assets/8fb1ac20-156b-4f1a-bab3-f6bf5e7808b8" />

## Gateway Load Balancer
* Deploy, scale, and manage a fleet of 3rd party network virtual appliaces in AWS
* Example: firewalls, instrusion detection and prevension systems, deep packet inspection systems, payload manipulation etc.,
<img width="1578" height="861" alt="image" src="https://github.com/user-attachments/assets/1ec53cea-ea35-431d-86cd-cbd291d2897f" />
<img width="1578" height="861" alt="image" src="https://github.com/user-attachments/assets/dc3762a9-eae8-4a32-8032-69c56f234d21" />

## SSL/ TLS
<img width="862" height="459" alt="image" src="https://github.com/user-attachments/assets/f6d0c68a-df16-4a5a-821a-1f4142cd021f" />

