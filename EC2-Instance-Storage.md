What is an EBS Volume ?

An **EBS (Elastic Block Store)** Volume is a network drive you can attach to your instances while they run
It allows your instances to persist data, even after their termination.
**EBS is a network drive**.
EBS can **only be attached the instances in same AZ**. To move EBS columes across AZs, you first need to **snapshot** it.
They can only be m**outed to one instance** at a time.
Can be attached or detached to/from EC2 instance.
One EC2 instance can be linked to multiple EBS volumes.


