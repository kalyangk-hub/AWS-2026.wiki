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


# EC2 instance purchase options
**Core Purchase Options**
* On-Demand Instances - Pay for compute capacity by the second (60-second minimum) with no long-term commitments or upfront fees. Best for short-term, irregular, or testing workloads.
* Savings Plans - Commit to a consistent amount of usage measured in dollar/hour ($/hr) for a 1- or 3-year term. Offers up to a 72% discount with flexibility across instance families, sizes, and regions.
* Reserved Instances (RIs): Commit to a specific instance configuration, region, and 1- or 3-year term. Provides billing discounts (up to 72%–75% off) via Standard or Convertible options.
* Spot Instances - Request spare, unused AWS compute capacity at up to a 90% discount. Ideal for fault-tolerant, flexible, or interruptible workloads, as AWS can reclaim the instance with a 2-minute warning.

**Dedicated and Capacity Options**
* Dedicated Hosts - Book an entire **physical server** for your exclusive use. Helpful for strict compliance or bringing existing per-socket/per-core software licenses.
* Dedicated Instances - Run your instances on hardware isolated at the host level from other AWS accounts. Billed hourly plus an additional fee per active region.
* Capacity Reservations - Reserve On-Demand compute capacity in a specific Availability Zone (AZ) for any duration without a long-term commitment or billing discount.
* Capacity Blocks for ML: Reserve **clusters of specialized GPU** instances ahead of time for **machine learning** workloads.
