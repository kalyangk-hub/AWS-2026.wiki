## What is an EBS Volume ?

An **EBS (Elastic Block Store)** Volume is a network drive you can attach to your instances while they run
It allows your instances to persist data, even after their termination.
**EBS is a network drive**.
EBS can **only be attached the instances in same AZ**. To move EBS columes across AZs, you first need to **snapshot** it.
They can only be m**outed to one instance** at a time.
Can be attached or detached to/from EC2 instance.
One EC2 instance can be linked to multiple EBS volumes.


## EBS Snapshot

EBS snapshot is a backup of your EBS volume at a point in time.
EBS snapshot can be taken from a EBS volume in one AZ/Region and restore it to another AZ/Region

### Features
**EBS Snapshot Archive**
* Move a Snapshot to an "archive tier" which is 75% cheaper
* It takes between 24 to 72 hours for restoring the archive.

**Recycle Bin for EBS Snapshot**
* Setup rules to retain deleted snapshots so that they can be recovered from recycle bin in case of accidental deletion.
* Retention period can be from 1 day to 1 year

**Fast Snapshot Restore (FSR)**
* Force full initialization of snapshot to have no latency on the first use, but costs more money.


