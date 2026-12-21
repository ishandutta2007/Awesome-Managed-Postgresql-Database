# Awesome-Managed-Postgresql-Database

# Top Managed PostgreSQL Database Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Serverless Postgres, Managed Instances & Self-Hosted Distributions*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Managed PostgreSQL Databases**. These services run Postgres for you—handling provisioning, backups, patching, replication, and often autoscaling or scale-to-zero—so teams can use Postgres without operating the infrastructure themselves.

**Examples** include Neon, Supabase, Amazon RDS for PostgreSQL, Google Cloud SQL, Azure Database for PostgreSQL, Crunchy Bridge, Aiven for PostgreSQL, Timescale Cloud, EnterpriseDB BigAnimal, Oracle OCI Database with PostgreSQL, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source foundation at the engine and Kubernetes-operator layers**. **PostgreSQL** itself is open source and runs everywhere. **CloudNativePG** and **Crunchy PostgreSQL Operator** automate Postgres on Kubernetes—backups, failover, scaling—giving you a self-managed path to managed-like operations. The gap versus SaaS is **managed infrastructure and operational simplicity**—Neon's scale-to-zero compute and instant branching, Supabase's bundled auth/storage/realtime, and RDS's fully managed backups and patching are platform capabilities that self-hosted Postgres requires you to assemble.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Neon](https://neon.com/)**  
  **Serverless Postgres with scale-to-zero and instant branching**—built around **Lakebase Postgres** from Databricks . **Free plan**: 100 projects, 100 CU-hours/project, 1 GB storage/project (20 GB total), 5 GB egress/project, 10 branches/project . **Launch**: **$0.106/CU-hour**, $0.35/GB-month storage, 500 GB egress included then $0.09/GB . **Scale**: **$0.222/CU-hour**, up to 16 CU autoscaling or fixed sizes up to 56 CU . **No monthly minimum** on paid plans—pay only for what you use . **Cold starts**: a few hundred milliseconds from idle . **Best for**: developers wanting serverless Postgres with branching and scale-to-zero—accepting cold-start latency on idle databases.

- **[Supabase](https://supabase.com/)**  
  **Postgres with bundled auth, storage, and realtime**—database-only projects start at **$25/month on Pro** (includes $10 compute credits, 8 GB disk, 250 GB egress, 7-day backups) . **Free plan**: 500 MB database, shared CPU, 500 MB RAM, 2 active projects—but **pauses after a week of low activity** . **Pro projects never pause**—you pay for always-on compute . **Compute and disk costs scale** with instance size and extra storage; add-ons like PITR are priced separately . **Best for**: teams wanting a full backend platform—auth, storage, realtime—on top of Postgres.

- **[Amazon RDS for PostgreSQL](https://aws.amazon.com/rds/postgresql/)**  
  **Managed Postgres on AWS**—on-demand pricing with no upfront costs; **AWS Free Tier** includes 750 hours of db.t2.micro/ db.t3.micro Single-AZ, 20 GB gp2 storage, and 20 GB backups for one year . **Reserved Instances** offer 1- or 3-year discounts; **Database Savings Plans** provide flexible pricing . **T4g/T3 burstable instances** run in unlimited mode—CPU credits billed at **$0.075/vCPU-hour** if baseline is exceeded . **Best for**: AWS-native teams wanting fully managed Postgres with broad instance options and reserved-capacity discounts.

- **[Google Cloud SQL for PostgreSQL](https://cloud.google.com/sql/postgresql)**  
  **Managed Postgres on GCP**—example estimate: **db-standard-1 (1 vCPU, 3.75 GB RAM) + 100 GB SSD** in Iowa = **$65.14/month** (instance-time $49.31 + storage $15.83) on Enterprise edition . **High Availability** configuration available; committed use discounts reduce costs . **Best for**: GCP-native teams wanting managed Postgres with straightforward per-instance pricing.

- **[Azure Database for PostgreSQL](https://azure.microsoft.com/en-us/products/postgresql/)**  
  **Managed Postgres on Azure**—**Flexible Server** pricing is per vCore-hour for compute plus per GiB-month for storage and backup storage . **Example**: D4ds v5 (4 vCore, 16 GB) at **¥3.56/hour**; D8ds v5 at ¥7.12/hour . **Backup storage**: equal to provisioned storage is free—extra backup is billed per GiB . **Best for**: Azure-native teams wanting flexible server sizing with predictable hourly compute rates.

- **[Crunchy Bridge](https://www.crunchybridge.com/)**  
  **Managed Postgres with transparent per-instance pricing**—billed per second, prorated to the second . **Hobby tier**: **Hobby-1 (2 vCPU, 1 GB RAM) at $18/month**—best-effort support, PG15–18, AWS only . **Standard tier**: **Standard-4 (1 vCPU, 4 GB) at $70/month**; Standard-8 at $140; Standard-16 at $280 . **Memory-optimized tier**: **Memory-16 (2 vCPU, 16 GB) at $240/month**; Memory-32 at $480 . **Storage**: **$0.10/GB-month** on top of compute . **Best for**: teams wanting a Postgres specialist with predictable per-instance pricing—accepting AWS-only for some tiers.

- **[Aiven for PostgreSQL](https://aiven.io/postgresql)**  
  **Three tiers with clear upgrade paths**—**Free tier**: 1 CPU, 1 GB RAM, 1 GB storage, no cost (may power off after inactivity) . **Developer tier**: **$5/month**—dedicated VM that never powers off, 8 GB storage, Basic Support, production-ready side projects . **Professional tier**: high availability with automatic failover, PITR up to 30 days, choice of cloud and region—includes Startup, Business, and Premium plans . **Best for**: developers wanting a real Postgres instance at $5/month with a clear path to HA and PITR.

- **[Timescale Cloud (Tiger Data)](https://www.timescale.com/)**  
  **Time-series focused Postgres**—**Performance from $30/month** (compute only; storage, replicas, add-ons extra): 4 services, up to 8 CPU/32 GB RAM, 3-day PITR . **Scale from $36/month**: unlimited services, up to 32 CPU/128 GB, read replicas, multi-node HA, 14-day recovery, SOC 2 report . **Enterprise**: custom—up to 64 CPU/256 GB, HIPAA, SAML SSO, 180-day recovery . **Storage**: **$0.177/GB-month** on Performance, **$0.212/GB-month** on Scale (effective at 5× compression); **tiered storage to object storage at $0.021/GB-month** . **Best for**: teams running time-series workloads on Postgres—accepting compression-dependent storage economics.

- **[EnterpriseDB BigAnimal](https://www.enterprisedb.com/)**  
  **Postgres and EDB Postgres Advanced Server in your cloud account**—**PostgreSQL at $0.0856/vCPU-hour ($62.49/month per vCPU)**; **EDB Postgres Advanced Server at $0.2568/vCPU-hour ($187.46/month per vCPU)** . **HA multiplies vCPUs by replica count** . **BYOC**: EDB doesn't bill cloud infrastructure—your provider does . **Management costs**: **$400–$700/month** for a single region on BigAnimal's cloud; **Apache Superset add-on ~$150/month**; **PgBouncer adds extra VM costs** . **Best for**: enterprises wanting EDB's Oracle-compatible Postgres with BYOC flexibility—accepting management overhead.

- **[Oracle OCI Database with PostgreSQL](https://www.oracle.com/database/postgresql/)**  
  **Managed Postgres on OCI with disaggregated storage**—Oracle claims **half the price of Amazon Aurora and Google AlloyDB** for equivalent shapes . **Example**: Small (4 vCPU, 32 GB, 500 GB) at **$273.18/month** vs. Aurora db.r5.xlarge at $511.93 (1.87× OCI) and AlloyDB at $605.56 (2.2× OCI) . **Database Optimized Storage** separates compute and storage—independent scaling, fast recovery . **Best for**: OCI-centric teams wanting managed Postgres with competitive pricing and disaggregated storage architecture.

## Open-Source GitHub Projects

- **[PostgreSQL](https://github.com/postgres/postgres)**  
  **The open-source relational database** beneath every managed service listed here—ACID-compliant, extensible, with pgvector, PostGIS, and TimescaleDB extensions. **Best for**: teams wanting full control over their Postgres deployment—accepting operational ownership of backups, replication, patching, and monitoring.

- **[CloudNativePG](https://github.com/cloudnative-pg/cloudnative-pg)**  
  **Kubernetes operator for PostgreSQL**—automates failover, backups, scaling, and rolling updates on Kubernetes. **Best for**: Kubernetes-native teams wanting managed-like Postgres operations without a managed service—accepting cluster management overhead.

- **[Crunchy PostgreSQL Operator (PGO)](https://github.com/CrunchyData/postgres-operator)**  
  **Kubernetes operator for production Postgres**—high availability, disaster recovery, and scaling on Kubernetes. **Best for**: teams wanting Crunchy Data's operational expertise in a self-managed Kubernetes deployment.

### Additional Strong Open-Source Options

- **Patroni** — Template for PostgreSQL high availability with ZooKeeper, etcd, or Consul—automated failover and leader election. **Best for**: teams building custom HA Postgres deployments.
- **pgBackRest** — Reliable PostgreSQL backup and restore—parallel, compressed, encrypted backups with PITR. **Best for**: self-managed Postgres needing enterprise-grade backup tooling.
- **PgBouncer** — Lightweight connection pooler—essential for serverless and high-concurrency Postgres deployments. **Best for**: teams needing connection pooling without a managed service.

**Frameworks for building custom systems**: For **serverless Postgres with scale-to-zero and branching**, **Neon** provides CU-hour billing and instant branches—accepting cold-start latency on idle databases. For **a full backend platform with auth, storage, and realtime**, **Supabase** bundles services on top of Postgres—accepting pause behavior on Free and always-on compute on Pro. For **predictable per-instance pricing on a Postgres specialist**, **Crunchy Bridge** provides transparent per-second billing. For **time-series workloads**, **Timescale Cloud** offers tiered storage and compression-dependent pricing. For **self-managed Kubernetes Postgres**, **CloudNativePG** or **Crunchy PGO** automate operations—accepting cluster management. For **full control on your own infrastructure**, **PostgreSQL** plus **Patroni** and **pgBackRest** provide the building blocks.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Serverless vs. managed instances are distinct**: Neon and Aurora Serverless v2 scale compute to zero and bill for usage—accepting cold-start latency. Supabase Pro, RDS, Cloud SQL, Crunchy Bridge, and Aiven Developer sell always-on instances you size and pay for continuously . Choose based on whether your workload can tolerate sub-second to multi-second wake times.
- **Neon's Free plan suspends compute after 5 minutes—and it cannot be turned off**: Suspended compute accrues no CU-hours, but the first query after idle pays the cold-start penalty . Paid plans have no monthly minimum—you pay only for what you use .
- **Supabase Free projects pause after a week of low activity**: Pro projects never pause—you pay for always-on compute . **Database-only Pro projects start at $25/month** with $10 compute credits .
- **Timescale Cloud storage pricing assumes 5× compression**: Performance at $0.177/GB-month and Scale at $0.212/GB-month assume a 5× compression ratio—if your data compresses less, storage costs rise. Tiered storage to object storage at $0.021/GB-month bills the original uncompressed size .
- **EDB BigAnimal management costs add up**: Beyond vCPU pricing ($62.49/month per vCPU for PostgreSQL), BigAnimal charges **$400–$700/month** for management infrastructure in a single region on BigAnimal's cloud—and Apache Superset adds ~$150/month, PgBouncer adds VM costs .
- **Oracle OCI claims half the price of Aurora and AlloyDB**: Oracle's comparison shows Small (4 vCPU, 32 GB, 500 GB) at **$273.18/month** vs. Aurora at $511.93 and AlloyDB at $605.56—based on AWS US East pricing as of October 2023 and equivalent shapes . Verify current pricing and your specific configuration before committing.
