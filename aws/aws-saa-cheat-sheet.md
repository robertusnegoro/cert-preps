# AWS Solutions Architect Associate - Cheat Sheet

## 🆕 Latest & Newest Services (2024-2025)

| Service | Category | Status | Key Innovation |
|---------|----------|--------|----------------|
| **Bedrock AgentCore** | AI/ML | Latest | Complete AI agent platform with Runtime, Memory, Identity, Gateway, Code Interpreter, Browser Tool, and Observability |
| **Amazon Q** | AI/ML | Latest | Enterprise generative AI assistant with Developer, Business, and Apps variants |
| **Quick Suite** | AI/ML | Latest | Agentic AI platform connecting to 1000+ apps via Model Context Protocol (MCP) |
| **Bedrock Agents (Multi-Agent)** | AI/ML | Latest | Multi-agent collaboration for complex, multi-step tasks |
| **OpenAI Models on Bedrock** | AI/ML | Latest | gpt-oss-120B and gpt-oss-20B open-weight models now available |
| **Mistral Large 3** | AI/ML | Latest | Long-context, multimodal tasks on Bedrock |
| **AI Agents in Marketplace** | AI/ML | Latest | Third-party AI agents and tools available in AWS Marketplace |

## Compute Services

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **EC2 (Elastic Compute Cloud)** | Compute | Virtual servers in the cloud | On-demand, Reserved, Spot instances; Auto Scaling; Multiple instance types |
| **ECS (Elastic Container Service)** | Compute | Container orchestration service | Docker containers; Fargate (serverless) or EC2 launch types; Task definitions |
| **EKS (Elastic Kubernetes Service)** | Compute | Managed Kubernetes service | Kubernetes clusters; Auto-scaling; Integration with AWS services |
| **Lambda** | Compute | Serverless compute service | Event-driven; Pay per execution; Auto-scaling; Supports multiple languages |
| **Elastic Beanstalk** | Compute | Platform-as-a-Service (PaaS) | Deploy web applications; Auto-scaling; Load balancing; Health monitoring |
| **Batch** | Compute | Fully managed batch processing | Process large volumes of data; Job scheduling; Cost-effective |
| **Lightsail** | Compute | Simplified virtual private servers | Pre-configured templates; Fixed pricing; Ideal for simple applications |
| **App Runner** | Compute | Serverless container service | Deploy containerized apps; Auto-scaling; Source code to production |
| **ECS Anywhere** | Compute | Run ECS on-premises | Manage containers anywhere; Same ECS APIs; Hybrid deployments |
| **EKS Anywhere** | Compute | Run EKS on-premises | Kubernetes clusters anywhere; Same EKS experience; On-premises control |
| **Proton** | Compute | Container/serverless deployments | Infrastructure templates; Service templates; CI/CD integration |

## Storage Services

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **S3 (Simple Storage Service)** | Storage | Object storage service | 99.999999999% durability; Multiple storage classes; Versioning; Lifecycle policies |
| **S3 Glacier** | Storage | Long-term archival storage | Very low cost; Retrieval options (Expedited, Standard, Bulk); Vault lock |
| **EBS (Elastic Block Store)** | Storage | Block storage for EC2 instances | Persistent storage; Multiple volume types (gp3, io1, io2); Snapshots |
| **EFS (Elastic File System)** | Storage | Managed NFS file system | Shared file storage; Multiple AZ access; Auto-scaling; Pay per use |
| **FSx for Windows** | Storage | Managed Windows file server | SMB protocol; Active Directory integration; SSD/HDD options |
| **FSx for Lustre** | Storage | High-performance file system | HPC workloads; Machine learning; Sub-millisecond latencies |
| **Storage Gateway** | Storage | Hybrid cloud storage | File, Volume, Tape gateways; On-premises to cloud integration |
| **Backup** | Storage | Centralized backup service | Automated backups; Cross-region backup; Compliance-ready |
| **FSx for NetApp ONTAP** | Storage | Managed NetApp file system | NFS, SMB, iSCSI; Multi-AZ; Snapshots |
| **FSx for OpenZFS** | Storage | Managed OpenZFS file system | Linux workloads; NFS protocol; Snapshots |

## Database Services

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **RDS (Relational Database Service)** | Database | Managed relational databases | Supports MySQL, PostgreSQL, MariaDB, Oracle, SQL Server; Multi-AZ; Read replicas |
| **Aurora** | Database | High-performance relational database | MySQL/PostgreSQL compatible; Auto-scaling; 6 copies across 3 AZs; Serverless option |
| **DynamoDB** | Database | NoSQL database service | Serverless; Single-digit millisecond latency; Auto-scaling; Global tables |
| **DocumentDB** | Database | MongoDB-compatible database | Fully managed; High performance; Automatic backups |
| **Neptune** | Database | Graph database service | Property graph and RDF graph; ACID compliant; High availability |
| **ElastiCache** | Database | In-memory caching service | Redis or Memcached; Sub-millisecond latency; Session stores |
| **Redshift** | Database | Data warehousing service | Petabyte-scale; Columnar storage; SQL queries; Spectrum for S3 data |
| **Timestream** | Database | Time-series database | IoT and operational applications; Automatic scaling |

## Networking & Content Delivery

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **VPC (Virtual Private Cloud)** | Networking | Isolated cloud network | Custom IP ranges; Subnets; Route tables; Internet gateways |
| **CloudFront** | Networking | Content delivery network (CDN) | Global edge locations; DDoS protection; SSL/TLS; Signed URLs |
| **Route 53** | Networking | DNS and domain name service | Domain registration; Health checks; Routing policies; Latency-based routing |
| **API Gateway** | Networking | API management service | REST and WebSocket APIs; Authentication; Rate limiting; Caching |
| **Direct Connect** | Networking | Dedicated network connection | Private connectivity; Lower latency; Consistent network performance |
| **VPN** | Networking | Virtual private network | Site-to-Site VPN; Client VPN; IPsec encryption |
| **Transit Gateway** | Networking | Network transit hub | Connect VPCs and on-premises networks; Centralized routing |
| **PrivateLink** | Networking | Private connectivity | Access services privately; No internet gateway needed |
| **App Mesh** | Networking | Service mesh | Microservices communication; Traffic management; Observability |
| **Global Accelerator** | Networking | Improve global app performance | Static IP addresses; Automatic failover; Edge locations |
| **Cloud WAN** | Networking | Managed WAN service | Centralized network management; Global network; SD-WAN |
| **Local Zones** | Networking | Low-latency edge locations | Single-digit millisecond latency; Near major metro areas |
| **Wavelength** | Networking | 5G edge computing | Ultra-low latency; 5G networks; Mobile edge computing |
| **Outposts** | Networking | On-premises AWS infrastructure | Full AWS services on-premises; Hybrid cloud; Same APIs |

## Security, Identity & Compliance

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **IAM (Identity and Access Management)** | Security | User and access management | Users, groups, roles; Policies; MFA; Identity federation |
| **Cognito** | Security | User authentication and management | User pools; Identity pools; Social identity providers; MFA |
| **Secrets Manager** | Security | Secrets management service | Automatic rotation; Encryption; Integration with RDS, Redshift |
| **KMS (Key Management Service)** | Security | Encryption key management | Customer master keys (CMK); Encryption/decryption APIs; CloudTrail integration |
| **CloudHSM** | Security | Hardware security module | FIPS 140-2 Level 3; Single-tenant; Dedicated hardware |
| **WAF (Web Application Firewall)** | Security | Web application protection | SQL injection protection; XSS protection; Rate-based rules |
| **Shield** | Security | DDoS protection | Standard (free) and Advanced (paid); Always-on detection |
| **GuardDuty** | Security | Threat detection service | ML-powered; VPC flow logs; DNS logs; CloudTrail events |
| **Inspector** | Security | Security assessment service | Automated security assessments; EC2 and container images |
| **Macie** | Security | Data security service | Discover sensitive data; S3 bucket analysis; PII detection |
| **Certificate Manager** | Security | SSL/TLS certificates | Free certificates; Automatic renewal; Integration with CloudFront, ELB |
| **Artifact** | Security | Compliance reports | Compliance reports; Agreements; On-demand access |
| **Detective** | Security | Security investigation | Visualize security data; Root cause analysis; ML-powered |
| **Network Firewall** | Security | Managed network firewall | Stateful firewall; Intrusion prevention; Traffic filtering |
| **Firewall Manager** | Security | Centralized firewall management | Multi-account management; Security policies; Compliance |

## Management & Governance

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **CloudWatch** | Management | Monitoring and observability | Metrics; Logs; Alarms; Dashboards; Insights |
| **CloudFormation** | Management | Infrastructure as code | Templates (JSON/YAML); Stack management; Drift detection |
| **CloudTrail** | Management | API logging and auditing | API call logging; Compliance; Security analysis |
| **Config** | Management | Resource configuration tracking | Configuration history; Compliance rules; Change notifications |
| **Systems Manager** | Management | Operations management | Parameter Store; Patch Manager; Session Manager; Automation |
| **Trusted Advisor** | Management | Best practice recommendations | Cost optimization; Performance; Security; Fault tolerance |
| **Control Tower** | Management | Multi-account governance | Landing zone; Guardrails; Account factory |
| **Organizations** | Management | Multi-account management | Consolidated billing; Service control policies; Account management |
| **Service Catalog** | Management | IT service catalog | Standardized products; Version control; Access control |
| **Application Discovery** | Management | Discover on-premises apps | Application mapping; Dependency analysis; Migration planning |
| **Migration Hub** | Management | Migration tracking | Track migrations; Application discovery; Progress monitoring |
| **Resilience Hub** | Management | Resilience management | Assess resilience; Recommendations; Recovery objectives |
| **Fault Injection Simulator** | Management | Chaos engineering | Test resilience; Controlled experiments; Service disruption |

## Application Integration

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **SQS (Simple Queue Service)** | Integration | Message queuing service | Decouple applications; Standard and FIFO queues; Dead-letter queues |
| **SNS (Simple Notification Service)** | Integration | Pub/sub messaging service | Topics; Multiple protocols (HTTP, SMS, Email); Fan-out pattern |
| **EventBridge** | Integration | Event bus service | Event-driven architecture; Schema registry; Event routing |
| **Step Functions** | Integration | Serverless orchestration | State machines; Visual workflows; Error handling |
| **AppSync** | Integration | GraphQL API service | Real-time subscriptions; Offline support; Multiple data sources |

## Analytics

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **Kinesis** | Analytics | Real-time data streaming | Data Streams; Firehose; Analytics; Video Streams |
| **EMR (Elastic MapReduce)** | Analytics | Big data processing | Hadoop, Spark, HBase; Auto-scaling; Spot instances |
| **Athena** | Analytics | Serverless SQL queries | Query S3 data; Pay per query; Standard SQL; No infrastructure; Federated queries; WorkGroups |
| **QuickSight** | Analytics | Business intelligence | Dashboards; ML insights; Embedded analytics |
| **Glue** | Analytics | ETL service | Data catalog; ETL jobs; Crawlers; Schema discovery |
| **Data Pipeline** | Analytics | Data workflow orchestration | Schedule-driven; On-premises integration |

## AI & Generative AI Services

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **Bedrock** | AI/ML | Foundation model service | Access to multiple AI models (Claude, Llama, Titan, etc.); Custom models; Serverless |
| **Bedrock AgentCore** | AI/ML | AI agent platform | Build, deploy, operate AI agents; Runtime, Memory, Identity, Gateway, Code Interpreter, Browser Tool, Observability |
| **Bedrock Agents** | AI/ML | Multi-agent collaboration | Build networks of AI agents; Complex multi-step tasks; Agent orchestration |
| **Amazon Q** | AI/ML | Generative AI assistant | Enterprise AI assistant; Code generation; Documentation; Integration with AWS services |
| **Amazon Q Developer** | AI/ML | Developer AI assistant | Code generation; Debugging; Testing; IDE integration |
| **Amazon Q Business** | AI/ML | Business AI assistant | Enterprise knowledge base; Document Q&A; Data insights |
| **Amazon Q Apps** | AI/ML | Custom AI applications | Build custom AI apps; No-code/low-code; Enterprise-ready |
| **CodeWhisperer** | AI/ML | AI-powered code generation | Real-time code suggestions; Security scanning; Multi-language support |
| **Titan** | AI/ML | AWS foundation models | Text generation; Embeddings; Image generation; Multimodal capabilities |
| **Quick Suite** | AI/ML | Agentic AI platform | Quick Sight, Quick Research, Quick Flows, Quick Automate; Connect to 1000+ apps |
| **Kendra** | AI/ML | Intelligent enterprise search | Natural language search; Connectors to data sources; ML-powered ranking |
| **Textract** | AI/ML | Document text extraction | Extract text from documents; Forms and tables; Handwriting recognition |
| **Personalize** | AI/ML | Real-time personalization | Product recommendations; User segmentation; ML-powered |
| **Augmented AI (A2I)** | AI/ML | Human review workflows | Human-in-the-loop ML; Review predictions; Quality control |
| **DevOps Guru** | AI/ML | ML-powered operations insights | Anomaly detection; Proactive recommendations; Application health |
| **Lookout for Vision** | AI/ML | Computer vision for manufacturing | Defect detection; Anomaly detection; No ML expertise required |
| **Lookout for Equipment** | AI/ML | Predictive maintenance | Equipment failure prediction; Sensor data analysis; ML models |
| **Lookout for Metrics** | AI/ML | Anomaly detection for metrics | Time-series anomaly detection; Business metrics monitoring |
| **HealthLake** | AI/ML | Healthcare data analytics | FHIR-compliant; Health data analytics; ML insights |
| **FinSpace** | AI/ML | Financial data analytics | Financial data management; Time-series analytics; ML capabilities |

## Machine Learning

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **SageMaker** | ML | ML platform | Build, train, deploy models; Built-in algorithms; Notebooks; Studio; Feature Store |
| **SageMaker Studio** | ML | Integrated ML development | Jupyter notebooks; Model building; Collaboration; MLOps |
| **SageMaker Ground Truth** | ML | Data labeling service | Create labeled datasets; Active learning; Human-in-the-loop |
| **SageMaker Feature Store** | ML | Feature management | Store, share, discover features; Online/offline stores; Feature versioning |
| **SageMaker Pipelines** | ML | ML workflow orchestration | CI/CD for ML; Automated workflows; Model versioning |
| **SageMaker JumpStart** | ML | Pre-built ML solutions | Pre-trained models; Solution templates; One-click deployment |
| **Comprehend** | ML | Natural language processing | Sentiment analysis; Entity recognition; Language detection; Custom models |
| **Comprehend Medical** | ML | Medical NLP | Extract medical information; HIPAA-eligible; Medical entity recognition |
| **Rekognition** | ML | Image and video analysis | Face detection; Object detection; Content moderation; Celebrity recognition |
| **Rekognition Custom Labels** | ML | Custom image classification | Train custom models; No ML expertise; Object detection |
| **Polly** | ML | Text-to-speech | Multiple voices; SSML support; Neural voices; Long-form content |
| **Translate** | ML | Language translation | Real-time translation; Batch translation; Custom terminology; 75+ languages |
| **Transcribe** | ML | Speech-to-text | Real-time transcription; Custom vocabularies; Speaker identification; Medical transcription |
| **Transcribe Medical** | ML | Medical speech-to-text | Medical terminology; HIPAA-eligible; Clinical documentation |
| **Lex** | ML | Conversational interfaces | Chatbots; Voice interfaces; Natural language understanding; V2 with advanced features |
| **Forecast** | ML | Time-series forecasting | Accurate forecasts; No ML expertise required; Automatic feature engineering |
| **Fraud Detector** | ML | Fraud detection | Real-time fraud detection; ML models; Custom rules |
| **Monitron** | ML | Predictive maintenance | Equipment monitoring; Anomaly detection; Sensor-based ML |

## Developer Tools

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **CodeCommit** | Developer | Source control service | Git-based; Private repositories; Integration with CI/CD |
| **CodeBuild** | Developer | Build service | Continuous integration; Pay per use; Multiple languages |
| **CodeDeploy** | Developer | Deployment service | Automated deployments; EC2, Lambda, ECS; Rollback capability |
| **CodePipeline** | Developer | CI/CD service | Visual workflows; Multiple stages; Integration with other services |
| **CodeArtifact** | Developer | Package management | Maven, npm, pip repositories; Secure package storage; Integration with CI/CD |
| **CodeGuru** | Developer | Code review and profiling | Automated code reviews; Performance recommendations; Cost optimization |
| **CodeWhisperer** | Developer | AI-powered code generation | Real-time code suggestions; Security scanning; Multi-language support; IDE integration |
| **X-Ray** | Developer | Application tracing | Distributed tracing; Service map; Performance insights |
| **Cloud9** | Developer | Cloud-based IDE | Browser-based IDE; Pre-configured environments; Collaboration |
| **Amplify** | Developer | Full-stack app development | Frontend and backend; CI/CD; Hosting; Authentication |

## Migration & Transfer

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **DMS (Database Migration Service)** | Migration | Database migration | Homogeneous and heterogeneous migrations; Continuous replication |
| **SMS (Server Migration Service)** | Migration | Server migration | VM migration; Incremental replication; Minimal downtime |
| **Snow Family** | Migration | Data transfer devices | Snowball; Snowball Edge; Snowmobile; Offline data transfer |
| **DataSync** | Migration | Data transfer service | On-premises to AWS; Incremental transfers; Automatic verification |
| **Transfer Family** | Migration | Managed file transfer | SFTP, FTPS, FTP; S3 integration; User authentication |

## Cost Management

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **Cost Explorer** | Cost | Cost analysis and visualization | Cost trends; Forecasts; Reserved instance recommendations |
| **Budgets** | Cost | Cost and usage budgets | Budget alerts; Cost anomaly detection; Action plans |
| **Savings Plans** | Cost | Flexible pricing model | Compute Savings Plans; EC2 Instance Savings Plans |
| **Reserved Instances** | Cost | Discounted EC2 instances | 1 or 3 year terms; Up to 72% savings; Convertible options |

## Mobile Services

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **Mobile Hub** | Mobile | Mobile app backend | User authentication; Push notifications; Analytics |
| **Device Farm** | Mobile | Mobile app testing | Real devices; Automated testing; Remote access |

## AR & VR

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **Sumerian** | AR/VR | 3D content creation | Virtual reality; Augmented reality; No 3D expertise needed |

## Game Development

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **GameLift** | Gaming | Game server hosting | Managed game servers; Auto-scaling; Low latency |

## IoT Services

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **IoT Core** | IoT | Managed IoT platform | Device connectivity; Device shadows; Rules engine; MQTT, HTTP |
| **IoT Device Management** | IoT | Device lifecycle management | Fleet indexing; Jobs; Device provisioning |
| **IoT Analytics** | IoT | IoT data analytics | Process IoT data; SQL queries; Time-series data |
| **IoT Events** | IoT | IoT event detection | Detect events from IoT data; Rules; Actions |
| **IoT Greengrass** | IoT | Edge computing for IoT | Local compute; Offline operation; Lambda at edge |
| **IoT SiteWise** | IoT | Industrial IoT data | Collect, organize, analyze industrial data; Asset models |
| **IoT Things Graph** | IoT | Visual IoT workflows | Connect devices and services; Visual modeling |

## Media Services

| Service | Category | What It's Used For | Key Features |
|---------|----------|-------------------|--------------|
| **Elemental MediaConvert** | Media | Video file transcoding | Convert video formats; Broadcast workflows |
| **Elemental MediaLive** | Media | Live video streaming | Broadcast live video; DVR; Ad insertion |
| **Elemental MediaPackage** | Media | Video packaging | Prepare and protect video for delivery |
| **Elemental MediaStore** | Media | Media storage | Optimized storage for media; Low latency |
| **Elemental MediaTailor** | Media | Server-side ad insertion | Insert ads into video streams |
| **Kinesis Video Streams** | Media | Video streaming | Ingest video from devices; Real-time processing |

## Important Concepts

### Availability & Durability
- **Availability**: Uptime percentage (e.g., 99.99% = 4 nines)
- **Durability**: Data loss protection (e.g., S3 11 nines durability)
- **Multi-AZ**: High availability across Availability Zones
- **Multi-Region**: Disaster recovery across regions

### Storage Classes (S3)
- **Standard**: General purpose, frequently accessed
- **Standard-IA**: Infrequent access, lower cost
- **One Zone-IA**: Infrequent access, single AZ
- **Glacier Instant Retrieval**: Archive with instant access
- **Glacier Flexible Retrieval**: Archive (Standard, Expedited, Bulk)
- **Glacier Deep Archive**: Lowest cost, 12-hour retrieval
- **Intelligent-Tiering**: Automatic cost optimization

### EC2 Instance Types
- **General Purpose**: Balanced compute, memory, networking (M5, T3)
- **Compute Optimized**: High-performance processors (C5)
- **Memory Optimized**: Large memory workloads (R5, X1)
- **Storage Optimized**: High sequential I/O (I3, D2)
- **Accelerated Computing**: GPUs, FPGAs (P3, G4)

### Database Types
- **OLTP**: Online Transaction Processing (RDS, DynamoDB)
- **OLAP**: Online Analytical Processing (Redshift)
- **NoSQL**: Non-relational (DynamoDB, DocumentDB)
- **Graph**: Relationship data (Neptune)
- **In-Memory**: Caching (ElastiCache)

### Networking Concepts
- **VPC**: Virtual network in AWS
- **Subnet**: Range of IPs in VPC (Public/Private)
- **Internet Gateway**: Internet access for VPC
- **NAT Gateway**: Outbound internet for private subnets
- **Security Groups**: Stateful firewall (instance level)
- **NACLs**: Stateless firewall (subnet level)
- **Route Tables**: Control traffic routing

### Disaster Recovery Strategies
1. **Backup & Restore**: Lowest cost, longest RTO
2. **Pilot Light**: Minimal resources running
3. **Warm Standby**: Scaled-down version running
4. **Multi-Site Active/Active**: Full production in multiple sites

### AI/ML Concepts
- **Foundation Models**: Pre-trained large language models (LLMs) accessible via Bedrock
- **AI Agents**: Autonomous systems that can perform tasks, make decisions, and interact with systems
- **Multi-Agent Systems**: Networks of AI agents collaborating on complex tasks
- **RAG (Retrieval Augmented Generation)**: Combining retrieval with generation for accurate responses
- **Fine-tuning**: Customizing pre-trained models for specific use cases
- **Inference**: Running trained models to make predictions
- **Human-in-the-Loop**: Combining AI with human review (A2I)
- **Model Context Protocol (MCP)**: Protocol for connecting AI agents to tools and data sources

### Well-Architected Framework Pillars
1. **Operational Excellence**: Run and monitor systems
2. **Security**: Protect information and systems
3. **Reliability**: Recover from failures
4. **Performance Efficiency**: Use resources efficiently
5. **Cost Optimization**: Avoid unnecessary costs
6. **Sustainability**: Environmental impact
