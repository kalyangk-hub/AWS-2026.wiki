* Public vs Private IP and EC2 instances
* Elastic IP vs Route 53 vs Load Balancers
* Route 53 TTL, A records and Alias Records
* Maintaining EC2 instances manually vs Auto Scaling Groups
* Multi AZ to survive disasters
* ELB Health Checks
* Security Group Rules
* Reservation of capacity for cost savings when possible

Group 2
* ELB sticky sessions
* Web clients for storing cookies and making our web app stateless
* ElastiCache
* * ** for storing sessions (alternative: DynamoDB
 ** for caching data from RDS
 ** Multi AZ
* RDS
* * for storing user data
 ** Read replicas for scaling reads
 ** Multi AZ for disaster recovery
* Tight Security with security groups referencing each other

Group 3
* Aurora Db to have easy Multi-AZ and Read-Replicas
* Storing data in EBS (Single instance application) vs Storing data in EFS (Distributed application)
