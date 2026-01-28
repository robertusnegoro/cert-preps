# GCP Professional Cloud Architect - Cheat Sheet

## 🆕 Latest & Newest Services (2024-2025)

| Service | Category | Status | Key Innovation |
|---------|----------|--------|----------------|
| **Gemini 3** | AI/ML | Latest | Advanced reasoning, coding, and multimodal capabilities in Vertex AI |
| **Google Agentspace (Gemini Enterprise)** | AI/ML | Latest | AI agents for enterprises with Google-quality search and enterprise data access |
| **Gemini Code Assist** | AI/ML | Latest | AI-powered coding assistance for VS Code, JetBrains, Firebase with enterprise security |
| **NotebookLM Plus** | AI/ML | Latest | Enterprise information synthesis with podcast-like audio summaries, security features |
| **Cloud Service Mesh** | Networking | Latest | Fully managed service mesh based on Envoy/Istio, unifies VMs, containers, serverless |
| **Spanner Graph** | Database | Latest | Combines relational, graph, full-text, and vector search in single database |
| **Cloud Deploy** | DevOps | Latest | Managed continuous delivery service for containerized applications |
| **Direct VPC Egress** | Networking | Latest | Serverless services can connect directly to VPC without Serverless VPC Access |
| **Application Integration** | Integration | Latest | Low-code integration platform for connecting applications and data |
| **AlloyDB** | Database | Latest | PostgreSQL-compatible database with advanced analytics and AI integration |
| **Gemini Cloud Assist** | AI/ML | Latest | AI assistant for cloud operations and architecture guidance |

## Compute Services

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **Compute Engine** | Compute | Virtual machines in the cloud | Custom machine types; Preemptible VMs; Sustained use discounts; Live migration |
| **GKE (Google Kubernetes Engine)** | Compute | Managed Kubernetes service | Auto-scaling; Multi-cluster; Node pools; Workload identity |
| **Cloud Run** | Compute | Serverless container platform | Fully managed; Auto-scaling to zero; Pay per use; HTTP/2 and gRPC |
| **App Engine** | Compute | Platform-as-a-Service (PaaS) | Standard and Flexible environments; Auto-scaling; Versioning |
| **Cloud Functions** | Compute | Serverless functions | Event-driven; Pay per invocation; Multiple runtimes; Gen 2 with Cloud Run |
| **Cloud Batch** | Compute | Fully managed batch processing | Job scheduling; Cost-effective; Auto-scaling worker pools |
| **Bare Metal Solution** | Compute | Physical servers on Google Cloud | High-performance workloads; Oracle workloads; SAP HANA |
| **VMware Engine** | Compute | VMware workloads on Google Cloud | VMware Cloud Foundation; vSphere, vSAN, NSX |

## Storage Services

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **Cloud Storage** | Storage | Object storage service | Multi-regional, regional, nearline, coldline, archive classes; Lifecycle policies; Versioning |
| **Persistent Disk** | Storage | Block storage for VMs | SSD and HDD options; Snapshots; Regional persistent disks; Multi-writer |
| **Filestore** | Storage | Managed NFS file system | Standard, High Scale, Enterprise tiers; Zonal and regional options |
| **Cloud Storage FUSE** | Storage | Mount Cloud Storage as file system | POSIX-compliant; Local caching; High performance |
| **Local SSD** | Storage | High-performance local storage | Ephemeral; Very low latency; Attached to VM instances |

## Database Services

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **Cloud SQL** | Database | Managed relational databases | MySQL, PostgreSQL, SQL Server; Automated backups; Read replicas; High availability |
| **AlloyDB** | Database | PostgreSQL-compatible with analytics | Columnar engine; AI/ML integration; 4x faster than standard PostgreSQL |
| **Spanner** | Database | Globally distributed relational database | ACID transactions; 99.999% availability; Horizontal scaling; Multi-region |
| **Spanner Graph** | Database | Graph database on Spanner | ISO Graph Query Language (GQL); Vector search; GraphRAG support |
| **Firestore** | Database | NoSQL document database | Real-time updates; Automatic scaling; Multi-region replication |
| **Bigtable** | Database | NoSQL wide-column database | Low latency; High throughput; HBase compatible; Time-series data |
| **Memorystore** | Database | In-memory caching service | Redis and Memcached; Sub-millisecond latency; High availability |
| **BigQuery** | Database | Serverless data warehouse | Petabyte-scale; SQL queries; Machine learning; Federated queries |

## Networking & Content Delivery

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **VPC (Virtual Private Cloud)** | Networking | Isolated cloud network | Global; Subnets; Firewall rules; Custom routes |
| **Cloud Load Balancing** | Networking | Load balancing service | Global and regional; HTTP(S), TCP, UDP, SSL proxy; Auto-scaling |
| **Cloud CDN** | Networking | Content delivery network | Global edge locations; Cache invalidation; Signed URLs |
| **Cloud Armor** | Networking | DDoS protection and WAF | Layer 7 DDoS protection; WAF rules; Rate limiting; Bot management |
| **Cloud Interconnect** | Networking | Dedicated network connection | Dedicated and Partner Interconnect; Lower latency; Consistent performance |
| **Cloud VPN** | Networking | Virtual private network | Site-to-site VPN; Dynamic routing; HA VPN |
| **Cloud NAT** | Networking | Network address translation | Outbound internet for private instances; No public IPs needed |
| **Private Google Access** | Networking | Access Google APIs privately | No external IP needed; VPC internal access |
| **Serverless VPC Access** | Networking | Connect serverless to VPC | Cloud Functions and App Engine to VPC |
| **Direct VPC Egress** | Networking | Direct VPC connection for serverless | Cloud Run direct VPC access without Serverless VPC Access |
| **Cloud Service Mesh** | Networking | Managed service mesh | Traffic management; Observability; Zero-trust security; Istio-based |
| **Traffic Director** | Networking | Global traffic management | Service mesh control plane; Load balancing policies |
| **Network Service Tiers** | Networking | Network performance tiers | Premium (Google network) and Standard (ISP network) |

## Security, Identity & Compliance

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **IAM (Identity and Access Management)** | Security | User and access management | Roles; Service accounts; Policy binding; Conditional IAM policies |
| **Cloud Identity** | Security | Identity and access management | User management; SSO; Device management; Directory sync |
| **Secret Manager** | Security | Secrets management service | Versioning; Access control; Audit logging; Integration with services |
| **Cloud KMS** | Security | Key management service | HSM mode; Key rotation; Encryption at rest; Cloud HSM integration |
| **Cloud HSM** | Security | Hardware security module | FIPS 140-2 Level 3; Single-tenant; Dedicated hardware |
| **VPC Service Controls** | Security | Service perimeter | API access control; Data exfiltration prevention; Context-aware access |
| **Binary Authorization** | Security | Container image security | Image signing; Policy enforcement; Attestation |
| **Cloud Asset Inventory** | Security | Resource discovery and monitoring | Asset tracking; Change history; Policy compliance |
| **Security Command Center** | Security | Security and risk management | Threat detection; Vulnerability scanning; Compliance monitoring |
| **Access Context Manager** | Security | Context-aware access | Device and network-based access policies |
| **Certificate Manager** | Security | SSL/TLS certificate management | Automated provisioning; Renewal; Integration with load balancers |
| **Cloud DLP** | Security | Data loss prevention | PII detection; Data redaction; Classification |
| **Event Threat Detection** | Security | Threat detection | Anomaly detection; Security event analysis |
| **Web Security Scanner** | Security | Web vulnerability scanning | Automated scanning; OWASP Top 10; CI/CD integration |

## Management & Governance

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **Cloud Monitoring** | Management | Monitoring and observability | Metrics; Logs; Uptime checks; Dashboards; Alerting |
| **Cloud Logging** | Management | Log management service | Centralized logging; Log-based metrics; Export to BigQuery |
| **Cloud Trace** | Management | Distributed tracing | Latency analysis; Service dependencies; Performance insights |
| **Cloud Profiler** | Management | Application profiling | CPU and memory profiling; Production profiling; Low overhead |
| **Cloud Debugger** | Management | Application debugging | Production debugging; Snapshot and logpoint; No performance impact |
| **Error Reporting** | Management | Error tracking | Automatic error detection; Aggregation; Integration with services |
| **Cloud Deployment Manager** | Management | Infrastructure as code | Templates (YAML/Python); Stack management; Declarative |
| **Terraform** | Management | Infrastructure as code | Multi-cloud; State management; Provider for GCP |
| **Cloud Build** | Management | CI/CD service | Container builds; Triggers; Integration with source repos |
| **Cloud Deploy** | Management | Continuous delivery | Managed CD for containers; Progressive rollouts; Rollback |
| **Artifact Registry** | Management | Container and artifact storage | Docker images; Maven, npm, Python packages; Vulnerability scanning |
| **Cloud Console** | Management | Web-based management | Web UI; Resource management; Billing |
| **Cloud Shell** | Management | Browser-based terminal | Pre-authenticated; Pre-installed tools; Persistent disk |
| **Organization Policies** | Management | Resource governance | Constraints; Policy inheritance; Folder and project policies |
| **Resource Manager** | Management | Resource hierarchy | Organizations; Folders; Projects; IAM policies |
| **Cloud Billing** | Management | Billing and cost management | Budgets; Alerts; Cost reports; Export to BigQuery |

## Application Integration

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **Pub/Sub** | Integration | Messaging service | Topics and subscriptions; At-least-once delivery; Ordering keys |
| **Cloud Tasks** | Integration | Task queue service | HTTP targets; Rate limiting; Retry logic; App Engine integration |
| **Cloud Scheduler** | Integration | Job scheduling service | Cron-based scheduling; HTTP, Pub/Sub, App Engine targets |
| **Application Integration** | Integration | Low-code integration platform | Connect applications; Data transformation; Workflow automation |
| **Eventarc** | Integration | Event routing | Event-driven architecture; Multiple event sources; Cloud Run targets |
| **Workflows** | Integration | Serverless orchestration | Visual workflows; YAML-based; Error handling; Retries |
| **Apigee** | Integration | API management | API gateway; Analytics; Developer portal; Rate limiting |

## Analytics & Big Data

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **BigQuery** | Analytics | Serverless data warehouse | SQL queries; Machine learning; Federated queries; Streaming inserts |
| **BigQuery ML** | Analytics | Machine learning in BigQuery | Train models with SQL; No data movement; Multiple model types |
| **Dataflow** | Analytics | Stream and batch processing | Apache Beam; Auto-scaling; Serverless; Exactly-once processing |
| **Dataproc** | Analytics | Managed Hadoop/Spark | Apache Spark, Hadoop, Hive, Pig; Auto-scaling; Preemptible VMs |
| **Dataprep** | Analytics | Data preparation service | Visual data transformation; No coding required |
| **Data Fusion** | Analytics | Cloud-native ETL/ELT | Visual pipeline builder; 150+ connectors; Data quality |
| **Composer** | Analytics | Managed Apache Airflow | Workflow orchestration; DAGs; Python-based |
| **Looker** | Analytics | Business intelligence | Data modeling; Dashboards; Embedded analytics |
| **Data Studio** | Analytics | Data visualization | Free BI tool; Interactive dashboards; Multiple data sources |
| **Analytics Hub** | Analytics | Data exchange platform | Share datasets; Secure data sharing; BigQuery integration |

## AI & Machine Learning

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **Vertex AI** | AI/ML | Unified ML platform | Model training; AutoML; Model serving; MLOps; Feature Store |
| **Vertex AI Platform** | AI/ML | End-to-end ML platform | Workbench; Pipelines; Experiments; Model Registry |
| **Gemini** | AI/ML | Large language models | Gemini 1.5 Pro, Ultra; Multimodal; Code generation; Reasoning |
| **Gemini 3** | AI/ML | Latest LLM model | Advanced reasoning; Coding capabilities; Multimodal |
| **Gemini Code Assist** | AI/ML | AI coding assistant | VS Code, JetBrains integration; Enterprise security |
| **Gemini Cloud Assist** | AI/ML | Cloud operations AI | Architecture guidance; Operations assistance |
| **Google Agentspace** | AI/ML | Enterprise AI agents | Task automation; Enterprise data access; Search integration |
| **Vertex AI Search** | AI/ML | Enterprise search | Natural language search; RAG; Multimodal search |
| **Vertex AI Conversation** | AI/ML | Conversational AI | Chatbots; Voice assistants; Multi-turn conversations |
| **AutoML** | AI/ML | Automated machine learning | Vision; Video; Natural Language; Tables; Translation |
| **Document AI** | AI/ML | Document processing | Form parsing; OCR; Entity extraction; Custom processors |
| **Vision AI** | AI/ML | Image analysis | Object detection; Face detection; Label detection; Safe search |
| **Natural Language AI** | AI/ML | Text analysis | Sentiment analysis; Entity recognition; Syntax analysis |
| **Translation AI** | AI/ML | Language translation | 100+ languages; Batch translation; Custom models |
| **Speech-to-Text** | AI/ML | Speech recognition | Real-time and batch; Multiple languages; Custom models |
| **Text-to-Speech** | AI/ML | Speech synthesis | Multiple voices; SSML; Neural voices |
| **Video AI** | AI/ML | Video analysis | Object tracking; Explicit content detection; Shot change detection |
| **Recommendations AI** | AI/ML | Product recommendations | Personalized recommendations; Real-time; E-commerce |
| **Contact Center AI** | AI/ML | Contact center solutions | Virtual agents; Agent assist; Insights |

## Developer Tools

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **Cloud Source Repositories** | Developer | Private Git repositories | Git-based; Integration with CI/CD; Mirror from GitHub/Bitbucket |
| **Cloud Build** | Developer | CI/CD service | Container builds; Triggers; Integration with repos; Multi-step builds |
| **Cloud Deploy** | Developer | Continuous delivery | Managed CD; Progressive rollouts; Canary and blue-green |
| **Artifact Registry** | Developer | Artifact storage | Docker, Maven, npm, Python; Vulnerability scanning |
| **Cloud Code** | Developer | IDE extensions | VS Code, IntelliJ; Local development; Debugging |
| **Cloud Shell** | Developer | Browser-based terminal | Pre-authenticated; gcloud, kubectl pre-installed |
| **Cloud SDK (gcloud)** | Developer | Command-line tools | CLI for GCP; Multiple tools; Local development |

## Migration & Transfer

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **Migrate for Compute Engine** | Migration | VM migration | Live migration; Minimal downtime; Assessment |
| **Migrate for Anthos** | Migration | Container migration | Kubernetes migration; Assessment; Modernization |
| **Database Migration Service** | Migration | Database migration | MySQL, PostgreSQL migrations; Minimal downtime |
| **Transfer Service** | Migration | Data transfer | Online and offline transfer; From AWS S3, Azure; Scheduled transfers |
| **Storage Transfer Service** | Migration | Bulk data transfer | High-speed transfer; From on-premises, AWS, Azure |
| **BigQuery Data Transfer Service** | Migration | Data pipeline | Automated data imports; SaaS connectors |

## Cost Management

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **Cloud Billing** | Cost | Billing management | Budgets; Alerts; Cost reports; Export to BigQuery |
| **Recommender** | Cost | Cost optimization | Recommendations; Rightsizing; Idle resources |
| **Sustained Use Discounts** | Cost | Automatic discounts | Automatic discounts for long-running VMs |
| **Committed Use Discounts** | Cost | Commitment discounts | 1 or 3 year commitments; Up to 70% savings |
| **Preemptible VMs** | Cost | Low-cost VMs | Up to 80% discount; Can be terminated; Short-lived workloads |

## Important Limits & Quotas to Know

### Compute Limits
- **VM Instances per Project**: 2,500 (can be increased)
- **Persistent Disk per Instance**: 257 TB
- **Local SSD per Instance**: 3 TB (24 x 375 GB)
- **Preemptible VMs**: Same limits as regular VMs
- **Custom Machine Types**: Up to 6.5 TB RAM, 96 vCPUs per instance
- **Cloud Run**: 1,000 concurrent requests per instance (default), 80 CPU, 8 GB memory per instance
- **Cloud Functions**: 8 GB memory, 540 seconds timeout (Gen 1), 60 minutes (Gen 2)
- **App Engine**: 60 minutes request timeout, 32 GB instance memory

### Storage Limits
- **Cloud Storage**: 5 TB per object, unlimited buckets, 10,000 requests/second per bucket
- **Persistent Disk**: 64 TB per disk, 257 TB per instance
- **Filestore**: 63.9 TB (Standard), 100 TB (High Scale), 10 TB (Enterprise Basic), 20 TB (Enterprise Standard)
- **BigQuery**: 10 GB free per month, 100 MB per query result, 1,000 concurrent queries per project

### Networking Limits
- **VPCs per Project**: 5 (can be increased)
- **Subnets per VPC**: 200
- **Firewall Rules per VPC**: 250 (can be increased to 1,000)
- **Routes per VPC**: 100 custom routes
- **Cloud Load Balancing**: 1,000 backend instances per backend service
- **Cloud VPN Tunnels**: 10 per VPC (can be increased)
- **Cloud Interconnect**: 50 Gbps per connection, 200 Gbps per project

### Database Limits
- **Cloud SQL**: 64,000 GB per instance, 10 read replicas per master
- **Spanner**: Unlimited storage, 10,000 nodes per instance
- **Firestore**: 1 GB free storage, 50,000 reads, 20,000 writes, 20,000 deletes per day
- **Bigtable**: 4 TB per node, unlimited nodes

### IAM Limits
- **IAM Policies per Resource**: 1,500 policy bindings
- **Service Accounts per Project**: 100 (can be increased to 1,000)
- **Custom Roles per Organization**: 300
- **IAM Conditions**: Complex expressions supported

### API Limits
- **API Requests**: Varies by service, typically 1,000-10,000 requests per 100 seconds per project
- **Cloud Build**: 120 build minutes per day (free tier), 10 concurrent builds
- **Pub/Sub**: 10,000 messages per second per topic (can be increased)

### Important Quota Concepts
- **Quotas vs Limits**: Quotas can be increased, limits are hard caps
- **Quota Scope**: Project-level (default), can be organization or folder level for some services
- **Quota Exceeded**: Requests fail with 429 (Too Many Requests) or 403 (Quota Exceeded)
- **Requesting Increases**: Via Cloud Console or support, typically approved within 24-48 hours

## Exam Tips & Tricks

### Study Strategy
1. **Focus on Cloud Run and Cloud Deploy** - These are heavily emphasized in the 2025 exam update
2. **Understand Application Integration** - New service, important for integration scenarios
3. **Master Direct VPC Egress** - Know when to use vs Serverless VPC Access
4. **AI/ML Services** - Vertex AI, Gemini models, Gemini Cloud Assist are important
5. **AlloyDB** - Understand when to use vs Cloud SQL vs Spanner
6. **Conditional IAM Policies** - Know how to implement context-aware access
7. **VPC Service Controls** - Understand service perimeters and data exfiltration prevention
8. **HSM Mode in Cloud KMS** - Know when to use HSM vs software keys

### Exam Domains (2025 Update)
1. **Designing and Planning Cloud Solution Architecture** (~25%)
   - Design for business requirements
   - Design for technical requirements
   - Design network architecture
   - Design for security and compliance

2. **Managing and Provisioning Solution Infrastructure**
   - Provision resources
   - Manage resources
   - Manage networking resources

3. **Designing for Security and Compliance**
   - Design for security
   - Design for compliance
   - Design for identity and access management

4. **Analyzing and Optimizing Technical and Business Processes**
   - Analyze and optimize business processes
   - Analyze and optimize technical processes
   - Analyze and optimize cost processes

5. **Managing Implementation**
   - Manage solution deployment
   - Manage solution testing
   - Manage solution monitoring

6. **Ensuring Solution and Operations Reliability**
   - Design for reliability
   - Ensure business continuity
   - Ensure disaster recovery

### What to Study Less (2025)
- **App Engine** - Reduced emphasis, focus on Cloud Run
- **Specific gcloud commands** - Understand concepts, not syntax
- **Pure lift-and-shift** - Focus on cloud-native solutions
- **Detailed networking** - Understand high-level concepts, not CIDR details
- **Specific quota numbers** - Understand quota concepts, not exact numbers

### Case Studies to Review
- **Altostrat Media** - Media streaming, content delivery
- **Cymbal Retail** - E-commerce, retail operations
- **EHR Healthcare** - Healthcare data, compliance
- **KnightMotives Automotive** - Manufacturing, IoT

### Key Concepts to Master
- **Well-Architected Framework**: 6 pillars (Operational Excellence, Security, Reliability, Performance Optimization, Cost Optimization, Sustainability)
- **Testing Strategies**: Unit, integration, load, smoke tests
- **Multi-Region vs Multi-Zone**: When to use each
- **Data Lifecycle**: Hot, warm, cold, archive storage tiers
- **Disaster Recovery**: RTO and RPO concepts
- **Cost Optimization**: Sustained use, committed use, preemptible VMs
- **Security**: Defense in depth, zero trust, encryption at rest and in transit

### Common Exam Scenarios
1. **High Availability**: Multi-region, multi-zone, load balancing
2. **Cost Optimization**: Right-sizing, committed use, preemptible VMs
3. **Security**: IAM, encryption, VPC Service Controls, Binary Authorization
4. **Scalability**: Auto-scaling, load balancing, managed services
5. **Disaster Recovery**: Backup strategies, RTO/RPO requirements
6. **Migration**: Lift-and-shift vs cloud-native, database migration
7. **Monitoring**: Cloud Monitoring, Logging, Trace, Error Reporting

## Important Concepts

### Availability & Durability
- **Availability**: Uptime percentage (e.g., 99.99% = 4 nines)
- **Durability**: Data loss protection (e.g., Cloud Storage 99.999999999% durability)
- **Multi-Zone**: High availability within a region
- **Multi-Region**: Disaster recovery across regions
- **SLA**: Service Level Agreement commitments (e.g., Compute Engine 99.99% uptime)

### Storage Classes (Cloud Storage)
- **Standard**: General purpose, frequently accessed
- **Nearline**: Infrequent access, 30-day minimum
- **Coldline**: Infrequent access, 90-day minimum
- **Archive**: Long-term archival, 365-day minimum
- **Multi-Regional**: Highest availability, global access
- **Regional**: Single region, lower cost than multi-regional
- **Dual-Region**: Two regions, high availability

### Machine Types (Compute Engine)
- **General Purpose**: Balanced (E2, N1, N2, N2D)
- **Compute Optimized**: High CPU (C2, C2D)
- **Memory Optimized**: High memory (M1, M2, M3)
- **Accelerator Optimized**: GPUs/TPUs (A2)
- **Shared Core**: Low cost (F1, G1)
- **Custom**: Configure vCPU and memory

### Database Types
- **OLTP**: Online Transaction Processing (Cloud SQL, Spanner, AlloyDB)
- **OLAP**: Online Analytical Processing (BigQuery)
- **NoSQL**: Non-relational (Firestore, Bigtable)
- **Graph**: Relationship data (Spanner Graph)
- **In-Memory**: Caching (Memorystore)

### Networking Concepts
- **VPC**: Global virtual network
- **Subnet**: Regional IP range in VPC
- **Firewall Rules**: Stateful firewall (project or network level)
- **Routes**: Control traffic routing
- **Cloud NAT**: Outbound internet for private instances
- **Private Google Access**: Access Google APIs without external IP
- **VPC Peering**: Connect VPCs
- **Shared VPC**: Share VPC across projects

### Disaster Recovery Strategies
1. **Backup & Restore**: Lowest cost, longest RTO
2. **Pilot Light**: Minimal resources running
3. **Warm Standby**: Scaled-down version running
4. **Multi-Site Active/Active**: Full production in multiple sites

### AI/ML Concepts
- **Vertex AI**: Unified ML platform
- **AutoML**: No-code ML model training
- **Custom Models**: Bring your own models
- **MLOps**: CI/CD for machine learning
- **Feature Store**: Centralized feature management
- **Model Registry**: Model versioning and management
- **Gemini**: Large language models
- **RAG (Retrieval Augmented Generation)**: Combining retrieval with generation

### Well-Architected Framework Pillars
1. **Operational Excellence**: Monitoring, logging, automation
2. **Security**: Identity, access control, encryption, compliance
3. **Reliability**: High availability, disaster recovery, testing
4. **Performance Optimization**: Right-sizing, caching, CDN
5. **Cost Optimization**: Committed use, preemptible, rightsizing
6. **Sustainability**: Carbon footprint, resource efficiency

### Service Mesh Concepts
- **Cloud Service Mesh**: Managed Istio/Envoy
- **Traffic Management**: Load balancing, routing, canary deployments
- **Security**: mTLS, authentication, authorization
- **Observability**: Metrics, logs, traces
- **Zero Trust**: Verify every request

### Serverless Concepts
- **Cloud Run**: Container-based serverless
- **Cloud Functions**: Function-based serverless
- **Auto-scaling**: Scale to zero, scale to millions
- **Pay per Use**: Only pay for what you use
- **Direct VPC Egress**: Direct VPC access without Serverless VPC Access connector

### IAM Best Practices
- **Principle of Least Privilege**: Minimum required permissions
- **Service Accounts**: For applications, not users
- **Custom Roles**: When predefined roles don't fit
- **Conditional IAM**: Context-aware access (time, IP, device)
- **Organization Policies**: Enforce constraints across projects

### Cost Optimization Strategies
- **Sustained Use Discounts**: Automatic for long-running VMs
- **Committed Use Discounts**: 1 or 3 year commitments
- **Preemptible VMs**: Up to 80% discount for fault-tolerant workloads
- **Right-sizing**: Match resources to actual needs
- **Recommender**: AI-powered optimization suggestions
- **Lifecycle Policies**: Automate storage class transitions
