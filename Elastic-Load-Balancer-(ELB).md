## Elastic Load Balancer (ELB)
An AWS ELB (Elastic Load Balancing) is a fully managed service that automatically distributes incoming application traffic across multiple targets, such as EC2 instances, containers (ECS), and IP addresses.

## Key Benefits of ELB
• Managed Scaling: You do not need to manage the infrastructure of the load balancer itself; AWS automatically scales the ELB up or down to handle changes in traffic volumes.
• SSL/TLS Decryption: You can offload your SSL certificates to the ELB, allowing it to handle heavy cryptographic decryption before passing clean traffic to your EC2 instances.
• Security Integration: ELBs integrate natively with AWS WAF (Web Application Firewall) to block malicious attacks like SQL injection and cross-site scripting before they ever touch your backend.

## Types of AWS load balancers

<img width="731" height="564" alt="image" src="https://github.com/user-attachments/assets/9a05a6ff-d39a-4cb0-82af-2b22f632e89d" />
