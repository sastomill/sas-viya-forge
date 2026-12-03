## Solution overview

### Assumptions

<!--- Provide any assumptions that are made in creating this implementation guide -->

### Solution

<!-- Provide the instructions on how to achieve the desired outcome as described in the scenario.
If the implementation is complex, you can create multiple pages that make up the solution. In this case, link all pages from the index.md file -->

# Representative Workload

Hardware sizing estimates (i.e., sizings) are unique to every workload and derived from the combination of SAS offering(s), data loaded for analysis, user/job/session concurrency, run-time expectations, run-time windows and many other factors. It is important when considering a SAS Viya deployment to engage SAS representatives and request a free hardware sizing estimate tailored to your workload and operational requirements.

Hardware sizing estimates distinguish between two workload levels. Day-one, or baseline, reflecting lighter workloads and reduced hardware requirements. Day-n reflecting a full-capacity workload including higher concurrency, larger data volumes, and additional parallel job execution.

Baseline estimates are represented by "minimum" node counts, while full-capacity estimates are represented by "maximum" node counts. If minimum node counts are not specified, the baseline value should be assumed to equal the maximum node count.

Hardware estimates for the Compute, Stateful, and Stateless node pools assume cluster autoscaling is enabled (default ship option). As of this writing, the CAS (Cloud Analytic Services) node pool cannot be scaled automatically with kubernetes technologies like horizontal pod auto-scale therefore, enabling cluster auto-scale has no effect on CAS.

The workload presented in Table 1 represents **full capacity for a typical, small SAS Viya 4 environment**. Including a mix of interactive, batch, analytic, and data-loading activities.

Workloads are evaluated for <u>two</u> distinct operational requirements. Prime time, representing typical business hour processing and batch window representing after hours processing. This workload assumes that the batch window does not overlap with business hours.

The workload represents a hybrid SAS environment that combines traditional Base SAS batch/statistical workloads with modern SAS Viya visualization and machine learning workloads. Although the number of concurrent sessions is modest, the environment must support up to 75 GB **(aggregate)** of in-memory data for CAS processing, which is a primary driver of the infrastructure requirements.

**Table 1. Small Workload Model**

### DATA DETAILS

| Parameter | Value |
| --- | --- |
| Total Data Size Lifted into Memory for Viya (in MB/GB/TB) | 75 GB |

## RUNS IN COMPUTE

| Parameter | Value |
| --- | --- |
| SAS ETL, BASIC STATISTICS, ADV. ANALYTICS (SAS v9), PRIME TIME |  |
| Concurrent Session for SAS9 Data Prep/ETL | 2 |
| Data Size for SAS9 Data Prep/ETL (in MB/GB/TB) | 5 GB |
| Concurrent Sessions for SAS9 Basic Statistics | 1 |
| Data Size for SAS9 Basic Statistics (in MB/GB/TB) | 2 GB |
| Concurrent Sessions for SAS9 Advanced Analytics | 1 |
| Data Size for SAS9 Advanced Analytics (in MB/GB/TB) | 2 GB |
| Concurrent Sessions for SAS9 Stored Process (STP) | 0 |
| Data Size for SAS9 Stored Process (STP) (in MB/GB/TB) | 0 |
| SAS ETL, BASIC STATISTICS, ADV. ANALYTICS (SAS v9), BATCH WINDOW |  |
| Concurrent Session for SAS9 Data Prep/ETL | 2 |
| Data Size for SAS9 Data Prep/ETL (in MB/GB/TB) | 5 GB |
| Concurrent Sessions for SAS9 Basic Statistics | 1 |
| Data Size for SAS9 Basic Statistics (in MB/GB/TB) | 2 GB |
| Concurrent Sessions for SAS9 Advanced Analytics | 1 |
| Data Size for SAS9 Advanced Analytics (in MB/GB/TB) | 2 GB |
| Concurrent Sessions for SAS9 Stored Process (STP) | 0 |
| Data Size for SAS9 Stored Process (STP) (in MB/GB/TB) | 0 |

### SAS/QC, BATCH WINDOW

| Parameter | Value |
| --- | --- |
| Concurrent SAS/QC Sessions | 1 |
| Average Size of SAS/QC Input Data (in MB/GB/TB) | 2 GB |

## RUNS IN CLOUD ANALYTICS SERVICES (CAS)

| Parameter | Value |
| --- | --- |

### SAS DATA PREPARATION AND DATA QUALITY (RUN IN CAS USING SAS STUDIO), BATCH WINDOW

| Parameter | Value |
| --- | --- |
| Concurrent Sessions for SAS Data Preparation | 1 |
| Data Size for SAS Data Preparation (in MB/GB/TB) | 5 GB |
| Concurrent Sessions for SAS Data Quality | 1 |
| Data Size for SAS Data Quality (in MB/GB/TB) | 2 GB |
| Concurrent Sessions for Join Tables | 1 |
| Data Size for SAS Join Tables (in MB/GB/TB) | 5 GB |
| SAS Data Prep (in CAS) will run sequentially | Yes |

### SAS VISUAL ANALYTICS, PRIME TIME

| Parameter | Value |
| --- | --- |
| Designer: Largest Data Set Concurrent Sessions | 1 |
| Designer: Largest Data Set Size (in MB/GB/TB) | 5 GB |
| Designer: Average Data Set Concurrent Sessions | 1 |
| Designer: Average Data Set Size (in MB/GB/TB) | 3 GB |
| Viewer: Largest Data Set Concurrent Sessions | 2 |
| Viewer: Largest Data Set Size (in MB/GB/TB) | 5 GB |
| Viewer: Average Data Set Concurrent Sessions | 2 |
| Viewer: Average Data Set Size (in MB/GB/TB) | 3 GB |
| Mobile Users: No. of Mobile Users | 0 |

### SAS VISUAL STATISTICS, PRIME TIME

| Parameter | Value |
| --- | --- |
| Concurrent Sessions Using Linear Regression | 1 |
| Data Size for Linear Regression (in MB/GB/TB) | 2 GB |
| Concurrent Sessions Using GLM | 1 |
| Data Size for GLM (in MB/GB/TB) | 2 GB |
| Concurrent Sessions Using Logistic Regression | 1 |
| Data Size for Logistic Regression (in MB/GB/TB) | 2 GB |
| Concurrent Sessions Using Decision Tree | 1 |
| Data Size for Decision Tree (in MB/GB/TB) | 2 GB |

### SAS VISUAL DATA MINING & MACHINE LEARNING, BATCH WINDOW

| Parameter | Value |
| --- | --- |
| Run This as Batch or at Prime-Time Hours? | Batch |
| Desired Programmatic Run Time (in Min). Default: 60 Minutes | 60 minutes |
| Desired Visual User Run Time (in Min). Default: 15 Minutes | 15 minutes |
| Programmatic Users Concurrent Sessions | 1 |
| Programmatic Users Data Size (in MB/GB/TB) | 5 GB |
| Visual Users Concurrent Sessions | 1 |
| Visual Users Data Size (in MB/GB/TB) | 5 GB |

### SAS MODEL MANAGER, BATCH WINDOW

| Parameter | Value |
| --- | --- |
| Batch: Number of Models Stored in the Model Repository | 10 |
| Batch: Total Input Data Stored in a Database or Local Disk Drive | Database |
| Batch: Total Size of Scoring Input Data Stored Locally in the Model Repository (in MB/GB) | 5 GB |
| Batch: Size of the Model Score Code Files (in MB/GB) | 100 MB |

# Hardware Estimate

Table 2 represents the hardware estimate "recommendation" for the typical small Viya workload as defined in the Representative Workload section. These guidelines do not attempt to account for all combinations of SAS Viya Platform offerings or workload combinations but are intended to illustrate hardware requirements for a typical small workload. SAS strongly recommends consulting with sizing experts to obtain an official hardware estimate based on your unique workload requirements. To request a hardware estimate, contact your SAS account representative. If you need assistance in determining your SAS account representative, send an email to [contactcenter@sas.com](mailto:contactcenter@sas.com).

Hardware estimates are presented as five distinct node pools; the representation is intended to identify resources required for each. The [SAS Viya Platform Administration Guide](https://go.documentation.sas.com/doc/ol/sasadmincdc/v_082/itopssr/n08i2gqb3vflqxn0zcydkgcood20.htm) recommends a minimum of three distinct node pools; Default (system), CAS and Viya others. However, the [SAS Viya Platform Operations Guide](https://go.documentation.sas.com/doc/en/itopscdc/v_081/dplyml0phy0dkr/p0om33z572ycnan1c1ecfwqntf24.htm#n0wj0cyrn1pinen1wcadb0rx6vbm:~:text=Nodes%20by%20Class-,Overview,-The%20SAS%20Viya) provides additional guidance on manually setting resource requests/limits to obtain a two-node, combined CAS/Compute node pool deployment.

> **Note:** Hardware estimates represent server infrastructure capacity only for a standalone deployment with no redundant failover components or secondary geographic sites. Architectural alternatives, disaster recovery (DR), high availability (HA), and other requirements are beyond the scope of this guide. For general recommendations that apply to all deployments, see [Requirements for All Platforms](https://go.documentation.sas.com/doc/sk/itopscdc/v_081/itopssr/n08i2gqb3vflqxn0zcydkgcood20.htm#n0pp8d309soqzvn11efjllcr299t).

## Workload Assumptions / Declarations

1. Data management activities are assumed to occur outside SAS In-Memory processing unless otherwise stated above. Resources required for those activities are not included in this sizing exercise.
2. Total Data Loaded into Memory can represent a single data set or the aggregate size of multiple data sets processed by SAS Viya.
3. All data size estimates assume data is stored using UTF-8 encoding; refer to the [SAS Documentation](https://go.documentation.sas.com/doc/en/pgmsascdc/9.4_3.5/movefile/n06qan4j3ffr6fn11bs4q11r8r56.htm) for additional details on encoding considerations and encoding impact on data size.
4. A session is defined as one or more users executing one or more requests. One user can instantiate multiple sessions (jobs) counting towards the aggregate session total in Table 1 and batch aggregate total.
5. Sizing estimates are directly influenced by changes in workload characteristics, including user/session concurrency, data volume, scheduling and processing complexity. **Variations in workload requirements have a direct impact on sizing estimates.**

**Table 2. Hardware Estimate – Azure (Customer Tenant)**

| Node | Instance Type | Instance Count | Total vCPU | Total RAM | Temp SSD (Per Instance) |
| --- | --- | --- | --- | --- | --- |
| System | E8s_v5 | 1 | 8 | 64 GB | 0 GB |
| CAS | E16ds_v5 | 1 | 16 | 128 GB | 600 GB |
| Compute | D4ds_v5 | Min: 1<br>Max: 2 | Min: 4<br>Max: 8 | Min: 16 GB<br>Max: 32 GB | 150 GB |
| Stateful | D4s_v5 | 2 | 8 | 32 GB | 0 GB |
| Stateless | D4s_v5 | Min: 4<br>Max: 5 | Min: 16<br>Max: 20 | Min: 64 GB<br>Max: 80 GB | 0 GB |
| External PostgreSQL | D4ds_v5 | 1 | 4 | 16 GB | 150 GB |

| Item | Value |
| --- | --- |
| Processor Type | Intel Xeon Platinum 8370C processors (2.8 GHz) |
| Network Interface | 10 GbE or higher |
| SAS software | SAS Viya 4 |
| Recommended CAS DISK CACHE | 150 GB |
| Recommended SASWORK | 40 GB |
| External PostgreSQL Storage | 128 GB Minimum |

# Hardware Recommendations

Hardware planning is a critical part of a successful SAS Viya deployment because the platform’s performance, scalability, resiliency, and operating cost are influenced by how infrastructure is matched to the expected workload. Processor generation and all-core clock speed, memory bandwidth, local temporary storage, remote shared storage, network bandwidth, and cloud-provider limits or throttling characteristics can materially affect performance. SAS hardware sizing estimates are based on heterogeneous clusters, where node pools commonly have different node pool instance types. Major cloud providers (AWS, Azure and Google Cloud) enforce strict homogenous node pools but permit a heterogeneous kubernetes cluster. Consult your preferred cloud provider for more details.

The instance family presented in the hardware estimate has been validated for price and performance balance in sustaining the mix of interactive, batch, analytic, and data-management activities presented in the Illustrative Workload section.

SAS Viya requires a posix-compliant, shared file system for deployment and operation. Storage planning must address throughput, IOPS (input/output operations per second), and latency, not just capacity. To choose the most suitable backend storage option, see the [**Decision Guide for NFS-Backed Storage in SAS Viya on Kubernetes.**](https://viyaforge.sas.com/en/guides/decision-guides/nfs-decision-guide/20260803/)

SAS Viya components place different demands on persistent volumes, shared file systems, and database storage. Evaluate each storage class against its intended purpose: low-cost, long-term persistence versus high-cost, high-performance data access. **High-performance, low-latency storage is particularly important for data access and for data-intensive CAS and Compute node pools. CAS_DISK_CACHE and SASWORK, respectively, require the highest-performing storage to optimize SAS Viya performance.** SASWORK, UTILLOC, and CAS Disk Cache are critical temporary storage locations and should not rely on the default 'emptyDir' configuration.

The following Hardware Recommendations/Assumptions and Declarations should also be considered during design phase for any SAS Viya deployment.

## Hardware Recommendations/Assumptions/Declarations

For best results, consider the following when planning infrastructure for all SAS Viya deployments.

1. Use only SAS hardware sizing estimate "recommended" instance types and size or comparable instance types with similar Intel processor generation, CPU headroom, speed, randomly accessible memory (RAM), sustained network bandwidth, local-storage capability, and burst limitations
2. Hardware sizing estimates are based on a minimum of Intel Xeon Platinum 8370C processors (2.8 GHz) or newer technologies, with hyper-threading enabled (two vCPUs = one physical CPU core) and supporting turbo boost to run above base frequency when conditions allow. *Item 2a:* Building on item 2, SAS software, including SAS Visual Statistics, provides logistic regression and log select capabilities. These and other SAS facilities are optimized for the Intel Math Kernel Library (MKL). SAS performance testing shows that math-intensive workloads perform better on Intel technology because of this deep MKL integration. CAS and Compute node pools are especially sensitive when running MKL-optimized SAS software.
3. "Total RAM" values represent usable memory available for SAS Viya workloads.
4. Hardware sizing estimates consider NUMA (Non-Uniform Memory Access) architecture. For optimal performance, estimates prioritize instances with high memory bandwidth and a single NUMA socket, where available, to minimize cross-socket memory access latency.
5. Hardware sizing estimates consider Accelerated Networking. For optimal performance, estimates assume Accelerated Networking is enabled for all SAS Viya node pools, with CAS and Compute node pools at a minimum, to reduce network latency, jitter, and CPU overhead. Network interfaces should sustain a minimum bandwidth of 10 GbE.
6. Hardware sizing estimates assume SAS Viya Workload Orchestration (WLO) is enabled, which is the default beginning with SAS Viya release 2023.08. WLO is a Kubernetes-native application that enhances job lifecycle management, resource allocation, and autoscaling for the compute node pool.
7. SAS Viya supports both internal and external PostgreSQL databases for the required infrastructure data server (IDS). SAS hardware sizing estimates default to an external, customer-managed database. The recommended PostgreSQL node or service (e.g., Azure Flexible Server) is a starting point only; actual storage requirements depend on operational practices such as log retention, backups, monitoring, and recovery. Where available, enabling the database [auto-grow](https://learn.microsoft.com/en-us/azure/postgresql/scale/how-to-auto-grow-storage?tabs=portal-enable-existing-server%2Cportal-disable-existing-server%2Cportal-enable-new-server) feature is highly recommended, together with active monitoring of database capacity, to avoid service interruptions caused by running out of disk space. *Item 7a:* Note: Some SAS solutions also require a common data store (CDS) database. Because this is a solution-specific requirement rather than a SAS Viya platform requirement, it is excluded from Table 2. Refer to the [SAS Documentation](https://go.documentation.sas.com/doc/sk/itopscdc/v_081/itopssr/p05lfgkwib3zxbn1t6nyihexp12n.htm) for more information.
8. SAS recommends using Proximity Placement Groups (PPGs) to optimize performance by minimizing cross-node communication latency.
9. Multi-Availability zone deployments are also supported although they inherently introduce additional cross-node latency. Reference: [Deploying SAS Viya on multi-AZ-enabled AKS clusters](https://viyaforge.sas.com/en/guides/deployment-guides/multiaz-azure/20260311/)
10. SAS Viya environments require persistent, shared storage for both system data and business data. Each can be provisioned as different storage classes and may have different performance characteristics. For customer data, SAS recommends targeting 90–150 MB/sec per physical core, consistent with the guidance for non-shared storage locations such as SASWORK, UTILLOC, CAS_DISK_CACHE, and the ECE cache. Lower-cost storage may be considered, depending on workload needs and SLA tolerance.

# Disclaimers

The SAS account team and customer are responsible for validating licensing requirements, deployment scope, solution entitlements, and any customer-specific constraints that may affect the final environment. The sizing recommendation should be reviewed in the context of the customer’s operational model, security requirements, cloud standards, and production-readiness expectations.

The SAS sizing team cannot guarantee service-level agreements, response times, or specific performance outcomes. Actual performance depends on factors outside the scope of this estimate, including application code quality, data shape, workload concurrency, competing resource consumption, shared infrastructure utilization, storage responsiveness, network latency, and operational configuration. The sizing recommendation should therefore be used as an informed planning baseline and refined as additional workload details, testing results, and production requirements become available.

Copyright © 2026, SAS Institute Inc., Cary, NC, USA. All Rights Reserved. SAS and all other product or service names mentioned are registered trademarks or trademarks of SAS Institute Inc. in the USA and other countries. ® indicates USA registration. Other brand and product names are trademarks of their respective companies. This document contains confidential and proprietary information belonging to SAS Institute Inc. It may include approaches, techniques, and other proprietary content, which must not be disclosed in whole or in part to third parties without the prior written consent of SAS. The hardware sizing estimate provided are not performance benchmarks and do not guarantee any specific performance. The use of or reliance on these estimates is at the customer's own risk. SAS disclaims any liability about the hardware sizing guidelines. The hardware sizing recommendations in this estimate are provided as a no-fee service. These recommendations are based on expected usage for a defined workload and SAS's knowledge and expertise in relation to their products. However, a customer's actual usage of SAS software on the recommended hardware may differ from the data considered, potentially leading to variations in performance. SAS disclaims any liability for (i) the hardware sizing recommendations provided in this estimate or (ii) the customer's reliance on these recommendations. The customer acknowledges responsibility for all costs related to procuring the recommended hardware and understands that changes in hardware may result in additional SAS software upgrade license fees.
