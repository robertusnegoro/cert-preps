# GCP Associate Cloud Engineer - Cheat Sheet

## 📋 Exam Overview

- **Duration**: 2 hours (120 minutes)
- **Questions**: 50-60 multiple choice and multiple select
- **Passing Score**: 700 out of 1000 (~70%)
- **Cost**: $125 USD
- **Validity**: 3 years
- **Recommended Experience**: 6+ months hands-on Google Cloud experience

## 🎯 Exam Domains & Weight

1. **Setting up a Cloud Solution Environment** (~23%)
2. **Planning and Implementing a Cloud Solution** (~30%)
3. **Deploying and Implementing a Cloud Solution** (~25%)
4. **Ensuring Successful Operation of a Cloud Solution** (~22%)

## 🆕 Latest & Newest Services (2024-2025)

| Service | Category | Status | Key Innovation |
|---------|----------|--------|----------------|
| **Gemini 3** | AI/ML | Latest | Advanced reasoning, coding, and multimodal capabilities in Vertex AI |
| **Cloud Service Mesh** | Networking | Latest | Fully managed service mesh based on Envoy/Istio |
| **Spanner Graph** | Database | Latest | Combines relational, graph, full-text, and vector search |
| **Cloud Deploy** | DevOps | Latest | Managed continuous delivery service for containers |
| **Direct VPC Egress** | Networking | Latest | Serverless services connect directly to VPC |
| **AlloyDB** | Database | Latest | PostgreSQL-compatible with advanced analytics |
| **VM Manager** | Compute | Latest | OS patch management and compliance for VMs |
| **Cloud NGFW** | Security | Latest | Next-generation firewall service |

## Domain 1: Setting up a Cloud Solution Environment (~23%)

### Resource Hierarchy

| Level | Description | Key Features |
|-------|-------------|--------------|
| **Organization** | Root node | Centralized policy management; Billing account association |
| **Folders** | Logical grouping | Organize projects; Apply policies; Nested folders supported |
| **Projects** | Base unit | Resource containers; Unique project ID; Billing account; APIs enabled |

**Key Commands**:
```bash
# List projects
gcloud projects list

# Create project
gcloud projects create PROJECT_ID --name="Project Name"

# Set project
gcloud config set project PROJECT_ID

# Get project info
gcloud projects describe PROJECT_ID
```

### IAM (Identity and Access Management)

#### IAM Concepts
- **Principals**: Users, service accounts, groups
- **Roles**: Collections of permissions
- **Policies**: Bindings of principals to roles
- **Service Accounts**: Accounts for applications, not users

#### Predefined Roles (Important for Exam)

| Role | Purpose | Key Permissions |
|------|---------|-----------------|
| **Owner** | Full control | All permissions + billing management |
| **Editor** | Modify resources | All permissions except IAM and billing |
| **Viewer** | Read-only access | List and get resources |
| **Compute Admin** | Compute Engine management | Create, delete, manage VMs |
| **Storage Admin** | Cloud Storage management | Full control of buckets and objects |
| **Network Admin** | VPC management | Create, modify, delete networks |
| **Security Admin** | Security management | Manage IAM, service accounts |
| **Service Account User** | Use service accounts | Impersonate service accounts |

**Key Commands**:
```bash
# Grant IAM role
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="user:email@example.com" \
  --role="roles/compute.admin"

# List IAM policy
gcloud projects get-iam-policy PROJECT_ID

# Create service account
gcloud iam service-accounts create SA_NAME \
  --display-name="Service Account Name"

# Grant role to service account
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="serviceAccount:SA_NAME@PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/storage.admin"
```

### Cloud Identity

- **Cloud Identity**: Identity and access management for organizations
- **Google Workspace**: Business productivity suite
- **User Management**: Create, manage users and groups
- **SSO (Single Sign-On)**: Federated identity with SAML

### API Enablement

**Key Commands**:
```bash
# List enabled APIs
gcloud services list --enabled

# Enable API
gcloud services enable compute.googleapis.com

# Enable multiple APIs
gcloud services enable compute.googleapis.com \
  storage-component.googleapis.com \
  bigquery.googleapis.com
```

**Common APIs to Enable**:
- `compute.googleapis.com` - Compute Engine
- `container.googleapis.com` - GKE
- `run.googleapis.com` - Cloud Run
- `cloudfunctions.googleapis.com` - Cloud Functions
- `storage-component.googleapis.com` - Cloud Storage
- `sqladmin.googleapis.com` - Cloud SQL
- `bigquery.googleapis.com` - BigQuery

### Cloud Observability

| Service | Purpose | Key Features |
|---------|---------|--------------|
| **Cloud Monitoring** | Metrics and dashboards | Uptime checks; Alerting; Custom metrics |
| **Cloud Logging** | Centralized logging | Log-based metrics; Export to BigQuery |
| **Error Reporting** | Error tracking | Automatic error detection; Aggregation |
| **Cloud Trace** | Distributed tracing | Latency analysis; Service dependencies |
| **Cloud Profiler** | Application profiling | CPU/memory profiling; Low overhead |
| **Cloud Debugger** | Production debugging | Snapshots; Logpoints; No performance impact |

**Key Commands**:
```bash
# View logs
gcloud logging read "resource.type=gce_instance"

# Create log-based metric
gcloud logging metrics create METRIC_NAME \
  --description="Description" \
  --log-filter="resource.type=gce_instance"

# List metrics
gcloud monitoring metrics-descriptors list
```

### Billing Configuration

**Key Concepts**:
- **Billing Account**: Payment method and budget management
- **Budgets**: Set spending limits and alerts
- **Billing Exports**: Export billing data to BigQuery
- **Quotas**: Resource limits per project

**Key Commands**:
```bash
# Link billing account to project
gcloud billing projects link PROJECT_ID \
  --billing-account=BILLING_ACCOUNT_ID

# Create budget
gcloud billing budgets create \
  --billing-account=BILLING_ACCOUNT_ID \
  --budget-amount=100USD \
  --threshold-rule=percent=50 \
  --threshold-rule=percent=90 \
  --threshold-rule=percent=100
```

### Quotas and Limits

**Key Concepts**:
- **Quotas**: Resource limits that can be increased
- **System Limits**: Hard limits that cannot be changed
- **Quota Scope**: Project, region, or zone level
- **Request Increases**: Via Console or support

**Important Quotas to Know**:
- **VM Instances**: 2,500 per project (can be increased)
- **Persistent Disk**: 257 TB per instance
- **Cloud Storage**: 5 TB per object
- **VPCs**: 5 per project (can be increased)
- **Firewall Rules**: 250 per VPC (can be increased to 1,000)

**Key Commands**:
```bash
# List quotas
gcloud compute project-info describe --project=PROJECT_ID

# Check specific quota
gcloud compute project-info describe \
  --project=PROJECT_ID \
  --format="get(quotas[].limit,quotas[].usage)"
```

### VPC Networking Setup

**Key Concepts**:
- **VPC**: Global virtual network
- **Subnet**: Regional IP range
- **Firewall Rules**: Control traffic (ingress/egress)
- **Routes**: Control traffic routing
- **Private Google Access**: Access Google APIs without external IP

**Key Commands**:
```bash
# Create VPC
gcloud compute networks create VPC_NAME \
  --subnet-mode=auto

# Create custom subnet
gcloud compute networks subnets create SUBNET_NAME \
  --network=VPC_NAME \
  --range=10.0.0.0/24 \
  --region=us-central1

# Create firewall rule
gcloud compute firewall-rules create RULE_NAME \
  --network=VPC_NAME \
  --allow=tcp:80,tcp:443 \
  --source-ranges=0.0.0.0/0
```

## Domain 2: Planning and Implementing a Cloud Solution (~30%)

### Compute Services

#### Compute Engine
**Instance Types**:
- **General Purpose**: E2, N1, N2, N2D (balanced CPU/memory)
- **Compute Optimized**: C2, C2D (high CPU)
- **Memory Optimized**: M1, M2, M3 (high memory)
- **Accelerator Optimized**: A2 (GPUs/TPUs)

**Key Features**:
- Custom machine types
- Preemptible VMs (up to 80% discount)
- Sustained use discounts (automatic)
- Live migration
- OS Login
- VM Manager (patch management)

**Key Commands**:
```bash
# Create VM instance
gcloud compute instances create INSTANCE_NAME \
  --zone=us-central1-a \
  --machine-type=e2-medium \
  --image-family=debian-11 \
  --image-project=debian-cloud \
  --boot-disk-size=20GB

# Create preemptible VM
gcloud compute instances create INSTANCE_NAME \
  --preemptible \
  --zone=us-central1-a

# Create instance with custom machine type
gcloud compute instances create INSTANCE_NAME \
  --custom-cpu=4 \
  --custom-memory=8 \
  --zone=us-central1-a
```

#### GKE (Google Kubernetes Engine)
**Key Concepts**:
- **Cluster**: Kubernetes cluster
- **Node Pool**: Group of nodes with same configuration
- **Workload Identity**: GCP IAM integration
- **Auto-scaling**: Cluster and node pool auto-scaling

**Key Commands**:
```bash
# Create GKE cluster
gcloud container clusters create CLUSTER_NAME \
  --zone=us-central1-a \
  --num-nodes=3 \
  --machine-type=e2-medium

# Create cluster with auto-scaling
gcloud container clusters create CLUSTER_NAME \
  --enable-autoscaling \
  --min-nodes=1 \
  --max-nodes=10 \
  --zone=us-central1-a

# Get cluster credentials
gcloud container clusters get-credentials CLUSTER_NAME \
  --zone=us-central1-a
```

#### Cloud Run
**Key Features**:
- Serverless containers
- Auto-scaling to zero
- Pay per use
- HTTP/2 and gRPC support
- Direct VPC Egress (new)

**Key Commands**:
```bash
# Deploy container to Cloud Run
gcloud run deploy SERVICE_NAME \
  --image=gcr.io/PROJECT_ID/IMAGE_NAME \
  --platform=managed \
  --region=us-central1

# Deploy with environment variables
gcloud run deploy SERVICE_NAME \
  --image=IMAGE_URL \
  --set-env-vars="KEY=VALUE" \
  --region=us-central1
```

#### Cloud Functions
**Key Features**:
- Serverless functions
- Event-driven
- Gen 1 and Gen 2 (Gen 2 uses Cloud Run)
- Multiple runtimes (Python, Node.js, Go, Java, .NET)

**Key Commands**:
```bash
# Deploy Cloud Function
gcloud functions deploy FUNCTION_NAME \
  --runtime=python39 \
  --trigger-http \
  --entry-point=hello_world \
  --source=.

# Deploy with environment variables
gcloud functions deploy FUNCTION_NAME \
  --set-env-vars="KEY=VALUE" \
  --runtime=python39 \
  --trigger-http
```

### Storage Services

#### Cloud Storage
**Storage Classes**:
- **Standard**: Frequently accessed
- **Nearline**: 30-day minimum, infrequent access
- **Coldline**: 90-day minimum, infrequent access
- **Archive**: 365-day minimum, long-term archival

**Key Features**:
- Lifecycle policies
- Versioning
- Object retention
- Signed URLs
- CORS configuration

**Key Commands**:
```bash
# Create bucket
gsutil mb -p PROJECT_ID -c STANDARD -l us-central1 gs://BUCKET_NAME

# Copy file to bucket
gsutil cp file.txt gs://BUCKET_NAME/

# Set lifecycle policy
gsutil lifecycle set lifecycle.json gs://BUCKET_NAME/

# Make bucket public
gsutil iam ch allUsers:objectViewer gs://BUCKET_NAME
```

#### Persistent Disk
**Types**:
- **Standard HDD**: Low cost, sequential workloads
- **SSD Persistent Disk**: Balanced performance
- **Balanced SSD**: Recommended for most workloads
- **Extreme SSD**: Highest performance

**Key Features**:
- Snapshots
- Regional persistent disks
- Multi-writer (for specific use cases)

**Key Commands**:
```bash
# Create disk
gcloud compute disks create DISK_NAME \
  --size=100GB \
  --type=pd-standard \
  --zone=us-central1-a

# Attach disk to VM
gcloud compute instances attach-disk INSTANCE_NAME \
  --disk=DISK_NAME \
  --zone=us-central1-a

# Create snapshot
gcloud compute disks snapshot DISK_NAME \
  --snapshot-names=SNAPSHOT_NAME \
  --zone=us-central1-a
```

#### Filestore
**Tiers**:
- **Standard**: Up to 63.9 TB
- **High Scale**: Up to 100 TB
- **Enterprise Basic**: Up to 10 TB
- **Enterprise Standard**: Up to 20 TB

**Key Commands**:
```bash
# Create Filestore instance
gcloud filestore instances create INSTANCE_NAME \
  --zone=us-central1-a \
  --tier=STANDARD \
  --file-share=name="share1",capacity=1TB \
  --network=name=VPC_NAME
```

### Database Services

#### Cloud SQL
**Supported Engines**:
- MySQL
- PostgreSQL
- SQL Server

**Key Features**:
- Automated backups
- Read replicas
- High availability
- Point-in-time recovery

**Key Commands**:
```bash
# Create Cloud SQL instance
gcloud sql instances create INSTANCE_NAME \
  --database-version=MYSQL_8_0 \
  --tier=db-n1-standard-1 \
  --region=us-central1

# Create database
gcloud sql databases create DATABASE_NAME \
  --instance=INSTANCE_NAME

# Create user
gcloud sql users create USER_NAME \
  --instance=INSTANCE_NAME \
  --password=PASSWORD
```

#### BigQuery
**Key Features**:
- Serverless data warehouse
- SQL queries
- Federated queries
- Machine learning (BigQuery ML)

**Key Commands**:
```bash
# Create dataset
bq mk --dataset --location=US PROJECT_ID:DATASET_NAME

# Load data from Cloud Storage
bq load --source_format=CSV \
  PROJECT_ID:DATASET_NAME.TABLE_NAME \
  gs://BUCKET_NAME/file.csv \
  schema.json

# Run query
bq query --use_legacy_sql=false \
  'SELECT * FROM `PROJECT_ID.DATASET_NAME.TABLE_NAME` LIMIT 10'
```

#### Firestore
**Key Features**:
- NoSQL document database
- Real-time updates
- Automatic scaling
- Multi-region replication

**Key Commands**:
```bash
# Initialize Firestore
gcloud firestore databases create \
  --location=us-central \
  --type=firestore-native
```

#### Spanner
**Key Features**:
- Globally distributed
- ACID transactions
- 99.999% availability
- Horizontal scaling

**Key Commands**:
```bash
# Create Spanner instance
gcloud spanner instances create INSTANCE_NAME \
  --config=regional-us-central1 \
  --description="Description" \
  --nodes=1

# Create database
gcloud spanner databases create DATABASE_NAME \
  --instance=INSTANCE_NAME
```

#### Bigtable
**Key Features**:
- NoSQL wide-column database
- Low latency
- High throughput
- HBase compatible

**Key Commands**:
```bash
# Create Bigtable instance
gcloud bigtable instances create INSTANCE_NAME \
  --cluster=CLUSTER_NAME \
  --cluster-zone=us-central1-a \
  --instance-type=PRODUCTION \
  --display-name="Display Name"
```

### Networking Resources

#### VPCs and Subnets
**Key Concepts**:
- **Auto mode VPC**: Automatically creates subnets in each region
- **Custom mode VPC**: Manual subnet creation
- **Subnet**: Regional IP range

**Key Commands**:
```bash
# Create auto mode VPC
gcloud compute networks create VPC_NAME \
  --subnet-mode=auto

# Create custom mode VPC
gcloud compute networks create VPC_NAME \
  --subnet-mode=custom
```

#### Firewall Rules
**Key Concepts**:
- **Ingress**: Incoming traffic
- **Egress**: Outgoing traffic
- **Priority**: Lower number = higher priority
- **Target tags**: Apply to specific instances

**Key Commands**:
```bash
# Create firewall rule
gcloud compute firewall-rules create RULE_NAME \
  --network=VPC_NAME \
  --allow=tcp:80,tcp:443 \
  --source-ranges=0.0.0.0/0 \
  --target-tags=web-server

# Create egress rule
gcloud compute firewall-rules create RULE_NAME \
  --network=VPC_NAME \
  --direction=EGRESS \
  --allow=tcp:443 \
  --destination-ranges=0.0.0.0/0
```

#### Cloud Load Balancing
**Types**:
- **HTTP(S) Load Balancing**: Global, layer 7
- **TCP/UDP Load Balancing**: Regional, layer 4
- **Internal Load Balancing**: Regional, internal only
- **Network Load Balancing**: Regional, high performance

**Key Commands**:
```bash
# Create backend service
gcloud compute backend-services create BACKEND_SERVICE_NAME \
  --protocol=HTTP \
  --health-checks=HEALTH_CHECK_NAME \
  --global

# Create URL map
gcloud compute url-maps create URL_MAP_NAME \
  --default-service=BACKEND_SERVICE_NAME \
  --global

# Create HTTP(S) proxy
gcloud compute target-https-proxies create PROXY_NAME \
  --url-map=URL_MAP_NAME \
  --ssl-certificates=CERT_NAME \
  --global
```

#### Cloud VPN
**Key Concepts**:
- **Site-to-Site VPN**: Connect on-premises to GCP
- **HA VPN**: High availability VPN
- **Dynamic routing**: BGP support

**Key Commands**:
```bash
# Create VPN gateway
gcloud compute vpn-gateways create GATEWAY_NAME \
  --network=VPC_NAME \
  --region=us-central1

# Create VPN tunnel
gcloud compute vpn-tunnels create TUNNEL_NAME \
  --peer-ip=PEER_IP \
  --shared-secret=SECRET \
  --vpn-gateway=GATEWAY_NAME \
  --region=us-central1
```

### Infrastructure as Code

#### Terraform
**Key Concepts**:
- Declarative infrastructure
- State management
- Provider for GCP

**Example**:
```hcl
resource "google_compute_instance" "vm" {
  name         = "my-vm"
  machine_type = "e2-medium"
  zone         = "us-central1-a"

  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-11"
    }
  }

  network_interface {
    network = "default"
  }
}
```

#### Deployment Manager
**Key Concepts**:
- Google Cloud native IaC
- YAML or Python templates
- Stack management

**Key Commands**:
```bash
# Create deployment
gcloud deployment-manager deployments create DEPLOYMENT_NAME \
  --config=config.yaml

# Update deployment
gcloud deployment-manager deployments update DEPLOYMENT_NAME \
  --config=config.yaml

# Delete deployment
gcloud deployment-manager deployments delete DEPLOYMENT_NAME
```

## Domain 3: Deploying and Implementing a Cloud Solution (~25%)

### Compute Engine Deployment

#### Managed Instance Groups (MIG)
**Key Features**:
- Auto-scaling
- Auto-healing
- Rolling updates
- Load balancing

**Key Commands**:
```bash
# Create instance template
gcloud compute instance-templates create TEMPLATE_NAME \
  --machine-type=e2-medium \
  --image-family=debian-11 \
  --image-project=debian-cloud

# Create managed instance group
gcloud compute instance-groups managed create GROUP_NAME \
  --template=TEMPLATE_NAME \
  --size=3 \
  --zone=us-central1-a

# Set auto-scaling
gcloud compute instance-groups managed set-autoscaling GROUP_NAME \
  --max-num-replicas=10 \
  --min-num-replicas=2 \
  --target-cpu-utilization=0.6 \
  --zone=us-central1-a
```

#### OS Login
**Key Features**:
- SSH key management
- IAM-based access
- No need for project-wide SSH keys

**Key Commands**:
```bash
# Enable OS Login on VM
gcloud compute instances add-metadata INSTANCE_NAME \
  --metadata enable-oslogin=TRUE \
  --zone=us-central1-a

# Grant OS Login role
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="user:email@example.com" \
  --role="roles/compute.osLogin"
```

#### VM Manager
**Key Features**:
- OS patch management
- Compliance reporting
- Automated patching

**Key Commands**:
```bash
# Create patch deployment
gcloud compute os-config patch-deployments create DEPLOYMENT_NAME \
  --instance-filter-all \
  --schedule="0 2 * * *" \
  --duration=PT4H
```

### GKE Deployment

#### Cluster Configuration
**Key Commands**:
```bash
# Create cluster with specific configuration
gcloud container clusters create CLUSTER_NAME \
  --zone=us-central1-a \
  --num-nodes=3 \
  --machine-type=e2-medium \
  --enable-autoscaling \
  --min-nodes=1 \
  --max-nodes=10 \
  --enable-autorepair \
  --enable-autoupgrade

# Create node pool
gcloud container node-pools create POOL_NAME \
  --cluster=CLUSTER_NAME \
  --zone=us-central1-a \
  --machine-type=e2-medium \
  --num-nodes=3
```

#### Deploying Applications
**Key Commands**:
```bash
# Deploy application
kubectl create deployment DEPLOYMENT_NAME \
  --image=gcr.io/PROJECT_ID/IMAGE_NAME

# Expose deployment
kubectl expose deployment DEPLOYMENT_NAME \
  --type=LoadBalancer \
  --port=80 \
  --target-port=8080

# Scale deployment
kubectl scale deployment DEPLOYMENT_NAME --replicas=5
```

### Container Deployment

#### Cloud Run
**Key Commands**:
```bash
# Build and push container
gcloud builds submit --tag gcr.io/PROJECT_ID/IMAGE_NAME

# Deploy to Cloud Run
gcloud run deploy SERVICE_NAME \
  --image=gcr.io/PROJECT_ID/IMAGE_NAME \
  --platform=managed \
  --region=us-central1 \
  --allow-unauthenticated
```

#### Cloud Build
**Key Commands**:
```bash
# Submit build
gcloud builds submit --tag gcr.io/PROJECT_ID/IMAGE_NAME

# Create build trigger
gcloud builds triggers create cloud-source-repositories \
  --repo=REPO_NAME \
  --branch-pattern="^main$" \
  --build-config=cloudbuild.yaml
```

## Domain 4: Ensuring Successful Operation of a Cloud Solution (~22%)

### Monitoring and Logging

#### Cloud Monitoring
**Key Concepts**:
- **Metrics**: Time-series data
- **Dashboards**: Visualize metrics
- **Alerts**: Notify on conditions
- **Uptime Checks**: Monitor availability

**Key Commands**:
```bash
# Create uptime check
gcloud monitoring uptime-checks create \
  --display-name="Check Name" \
  --http-check-path="/health" \
  --resource-type=uptime-url

# Create alert policy
gcloud alpha monitoring policies create \
  --notification-channels=CHANNEL_ID \
  --display-name="Alert Name" \
  --condition-threshold-value=0.9 \
  --condition-threshold-duration=300s
```

#### Cloud Logging
**Key Concepts**:
- **Logs**: Application and system logs
- **Log-based Metrics**: Create metrics from logs
- **Log Sinks**: Export logs to destinations

**Key Commands**:
```bash
# View logs
gcloud logging read "resource.type=gce_instance" \
  --limit=50 \
  --format=json

# Create log sink to BigQuery
gcloud logging sinks create SINK_NAME \
  bigquery.googleapis.com/projects/PROJECT_ID/datasets/DATASET_NAME \
  --log-filter="resource.type=gce_instance"

# Create log-based metric
gcloud logging metrics create METRIC_NAME \
  --description="Error count" \
  --log-filter="severity>=ERROR"
```

### Performance Optimization

#### Compute Engine
- **Right-sizing**: Match VM size to workload
- **Preemptible VMs**: For fault-tolerant workloads
- **Sustained Use Discounts**: Automatic for long-running VMs
- **Committed Use Discounts**: 1 or 3 year commitments

#### Cloud Storage
- **Lifecycle Policies**: Automate storage class transitions
- **Nearline/Coldline/Archive**: Lower cost for infrequent access
- **Multi-regional**: For global access
- **Regional**: For single region, lower cost

#### BigQuery
- **Partitioning**: Improve query performance
- **Clustering**: Organize data for faster queries
- **Query Optimization**: Use best practices
- **Slot Reservations**: Guaranteed capacity

### Maintenance and Updates

#### GKE
- **Auto-upgrade**: Automatic node upgrades
- **Auto-repair**: Automatic node repair
- **Rolling Updates**: Zero-downtime updates
- **Blue-Green Deployments**: Switch between versions

#### Compute Engine
- **Live Migration**: No downtime during maintenance
- **VM Manager**: Automated patching
- **Instance Templates**: Consistent deployments

## Important Limits & Quotas

### Compute Limits
- **VM Instances per Project**: 2,500 (can be increased)
- **Persistent Disk per Instance**: 257 TB
- **Local SSD per Instance**: 3 TB (24 x 375 GB)
- **Preemptible VMs**: Same limits as regular VMs
- **Cloud Run**: 1,000 concurrent requests per instance (default)
- **Cloud Functions**: 8 GB memory, 540 seconds timeout (Gen 1)

### Storage Limits
- **Cloud Storage**: 5 TB per object, unlimited buckets
- **Persistent Disk**: 64 TB per disk, 257 TB per instance
- **Filestore**: 63.9 TB (Standard), 100 TB (High Scale)
- **BigQuery**: 10 GB free per month, 100 MB per query result

### Networking Limits
- **VPCs per Project**: 5 (can be increased)
- **Subnets per VPC**: 200
- **Firewall Rules per VPC**: 250 (can be increased to 1,000)
- **Routes per VPC**: 100 custom routes
- **Cloud Load Balancing**: 1,000 backend instances per backend service

### Database Limits
- **Cloud SQL**: 64,000 GB per instance, 10 read replicas per master
- **Spanner**: Unlimited storage, 10,000 nodes per instance
- **Firestore**: 1 GB free storage, 50,000 reads per day (free tier)
- **Bigtable**: 4 TB per node, unlimited nodes

## Exam Tips & Tricks

### Study Strategy
1. **Hands-on Practice**: Use Google Cloud Free Tier ($300 credit for 90 days)
2. **Complete Labs**: Qwiklabs/Cloud Skills Boost quests
3. **Practice Commands**: Know gcloud, gsutil, bq, kubectl commands
4. **Understand Concepts**: When to use which service
5. **Review Documentation**: Official Google Cloud documentation

### Key Topics to Master
- **IAM**: Roles, service accounts, policies
- **Compute**: Compute Engine, GKE, Cloud Run, Cloud Functions
- **Storage**: Cloud Storage, Persistent Disk, Filestore
- **Databases**: Cloud SQL, BigQuery, Firestore, Spanner
- **Networking**: VPCs, firewall rules, load balancing
- **Monitoring**: Cloud Monitoring, Cloud Logging
- **Billing**: Budgets, quotas, cost optimization

### Common Exam Scenarios
1. **Setting up projects**: Resource hierarchy, IAM, APIs
2. **Deploying applications**: Compute Engine, GKE, Cloud Run
3. **Configuring storage**: Cloud Storage, Persistent Disk
4. **Setting up networking**: VPCs, firewall rules, load balancing
5. **Monitoring**: Cloud Monitoring, Cloud Logging, alerts
6. **Security**: IAM, service accounts, firewall rules

### Command Line Tips
- **Know gcloud commands**: Most common tool in exam
- **Understand flags**: --zone, --region, --project
- **Service accounts**: How to create and use
- **IAM commands**: Granting roles, managing policies
- **Resource creation**: VMs, disks, networks, etc.

### Time Management
- **2 hours for 50-60 questions**: ~2 minutes per question
- **Read carefully**: Understand what's being asked
- **Process of elimination**: Eliminate wrong answers
- **Flag difficult questions**: Review at the end

## Important Concepts

### Resource Hierarchy
- **Organization** → **Folders** → **Projects** → **Resources**
- Policies inherit from parent to child
- IAM policies can be set at each level

### IAM Best Practices
- **Principle of Least Privilege**: Grant minimum required permissions
- **Service Accounts**: For applications, not users
- **Predefined Roles**: Use when possible
- **Custom Roles**: When predefined don't fit

### Storage Classes
- **Standard**: Frequently accessed
- **Nearline**: 30-day minimum, infrequent access
- **Coldline**: 90-day minimum, infrequent access
- **Archive**: 365-day minimum, long-term archival

### Compute Options
- **Compute Engine**: VMs, full control
- **GKE**: Kubernetes, container orchestration
- **Cloud Run**: Serverless containers
- **Cloud Functions**: Serverless functions
- **App Engine**: PaaS, managed platform

### Networking Concepts
- **VPC**: Global virtual network
- **Subnet**: Regional IP range
- **Firewall Rules**: Control traffic (stateful)
- **Routes**: Control traffic routing
- **Private Google Access**: Access Google APIs without external IP

### Cost Optimization
- **Preemptible VMs**: Up to 80% discount
- **Sustained Use Discounts**: Automatic for long-running VMs
- **Committed Use Discounts**: 1 or 3 year commitments
- **Lifecycle Policies**: Automate storage class transitions
- **Right-sizing**: Match resources to actual needs

## Quick Reference: Essential Commands

### Project Management
```bash
gcloud config set project PROJECT_ID
gcloud projects list
gcloud projects describe PROJECT_ID
```

### Compute Engine
```bash
gcloud compute instances create INSTANCE_NAME --zone=ZONE
gcloud compute instances list
gcloud compute instances delete INSTANCE_NAME --zone=ZONE
```

### Cloud Storage
```bash
gsutil mb gs://BUCKET_NAME
gsutil cp file.txt gs://BUCKET_NAME/
gsutil ls gs://BUCKET_NAME/
```

### IAM
```bash
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="user:email@example.com" \
  --role="roles/compute.admin"
gcloud iam service-accounts create SA_NAME
```

### GKE
```bash
gcloud container clusters create CLUSTER_NAME --zone=ZONE
gcloud container clusters get-credentials CLUSTER_NAME --zone=ZONE
kubectl get nodes
```

### Cloud SQL
```bash
gcloud sql instances create INSTANCE_NAME --database-version=MYSQL_8_0
gcloud sql databases create DATABASE_NAME --instance=INSTANCE_NAME
```

### BigQuery
```bash
bq mk --dataset PROJECT_ID:DATASET_NAME
bq query --use_legacy_sql=false 'SELECT * FROM TABLE'
```

---

**Last Updated**: January 2025

**Next Steps**: 
1. Complete hands-on labs in Cloud Skills Boost
2. Practice gcloud commands
3. Review official documentation
4. Take practice exams
5. Schedule your exam!

**Remember**: Hands-on experience is critical. Practice deploying real applications on Google Cloud!
