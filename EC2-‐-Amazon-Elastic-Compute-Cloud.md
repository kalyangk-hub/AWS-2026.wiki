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