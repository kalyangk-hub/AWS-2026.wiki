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
**General Purpose SSD (gp3)(1 GiB - 64 TiB)**: The default and recommended general-purpose volume. It offers a baseline of 3,000 IOPS and 125 MB/s throughput included in the base price, which can scale independently.
Can increase IOPS up to 80,000 and throughput up to 2000 MiB/s independently.

**General Purpose SSD (gp2)(1 GiB - 16 TiB)**: The older generation general-purpose volume where performance scales directly with the volume size. max IOPS is 16,000.
3 IOPS per Gib, means at 5,334 GiB we are at the max IOPS.

**Provisioned IOPS SSD (io2 / io2 Block Express)(4 GiB - 64 TiB)**: Engineered for mission-critical, low-latency, and high-performance databases like SAP HANA and Oracle. It scales up to 256,000 IOPS on Block Express. **IOPS:GiB ration of 1,000:1**

**Provisioned IOPS (I/O Operations Per Second) SSD (io1)(4 GiB - 16 TiB)**: A legacy high-performance option delivering up to 64,000 IOPS on most instances. Max PIOPS (Provision IOPS) is 64,000 for Nitro EC2 instances & 32,000 for other.
Can increase PIOPS independently from storage size; **IOPS:GiB ratio of 50:1**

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


## EC2 Instance storage vs EBS
<img width="731" height="619" alt="image" src="https://github.com/user-attachments/assets/9817ad6d-0da3-42b2-b169-3c9089b88b3c" />
<img width="731" height="425" alt="image" src="https://github.com/user-attachments/assets/ae497d1f-c46f-4b97-8754-573dcdaa87b8" />
