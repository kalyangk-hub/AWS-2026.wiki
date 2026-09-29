## What is an EBS Volume ?

An **EBS (Elastic Block Store)** Volume is a network drive you can attach to your instances while they run
It allows your instances to persist data, even after their termination.
**EBS is a network drive**.
EBS can **only be attached the instances in same AZ**. To move EBS columes across AZs, you first need to **snapshot** it.
They can only be m**outed to one instance** at a time.
Can be attached or detached to/from EC2 instance.
One EC2 instance can be linked to multiple EBS volumes.

## EBS Volume Types
### SSD-Backed Volumes (Transactional Workloads)
**General Purpose SSD (gp3)**: The default and recommended general-purpose volume. It offers a baseline of 3,000 IOPS and 125 MB/s throughput included in the base price, which can scale independently.

**General Purpose SSD (gp2)**: The older generation general-purpose volume where performance scales directly with the volume size.

**Provisioned IOPS SSD (io2 / io2 Block Express)**: Engineered for mission-critical, low-latency, and high-performance databases like SAP HANA and Oracle. It scales up to 256,000 IOPS on Block Express.

**Provisioned IOPS (I/O Operations Per Second) SSD (io1)**: A legacy high-performance option delivering up to 64,000 IOPS on most instances.
### HDD-Backed Volumes (Throughput-Intensive Workloads)
_Note: HDD volumes cannot be used as boot (root) volumes._

**Throughput Optimized HDD (st1)**: Designed for frequently accessed, throughput-heavy data like MapReduce, Kafka, and log processing.

**Cold HDD (sc1)**: The lowest-cost option built for large, infrequently accessed cold data sets and archives.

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


