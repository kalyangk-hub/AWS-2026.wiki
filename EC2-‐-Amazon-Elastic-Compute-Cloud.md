# Introduction



## Connecting to EC2 via SSH
Pre-requisites
1. Need to have KeyPair file that was downloaded while creating the EC2 instance

**Terminal command**

Navigate to the .pem file location

Optional: Grant the right permissions to the .per file using below command

`> chmod 0400 ec2keypair.pem`

The below command connects to the EC2 instance

`> ssh -i ec2keypair.pem ec2-user@3.87.92.102 `

_**ec2-user** - this is Amazon Linux AMI's default user_

_**3.87.92.102** - Public IP of the EC2 instance_

# EC2 Instance types

1. General-Purpose
Ideal for business critical applications, small and mid-sized databases, web tier applications, and more.

2. Compute Optimized
Ideal for high performance computing, batch processing, video encoding, and more.

3. Memory Optimized
Ideal for high performance databases, distributed web scale in-memory caches, real time big data analytics, and more.

4. Accelerated Computing
Ideal for machine learning, graphic intensive applications, gaming, and more.

5. Storage Optimized
Ideal for NoSQL databases, data warehousing, distributed file systems, and more.

Refer this link : https://aws.amazon.com/ec2/instance-types/
Another non AWS reference link : https://instances.vantage.sh/
