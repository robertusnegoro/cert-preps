# AWS Solutions Architect Associate - Study Guide

## Exam Overview

**Exam Code**: SAA-C03  
**Duration**: 130 minutes  
**Question Format**: Multiple choice, multiple response  
**Number of Questions**: 65 questions  
**Passing Score**: 720/1000 (72%)  
**Cost**: $150 USD  
**Language**: English, Japanese, Korean, Simplified Chinese

## Exam Domains & Weighting

1. **Design Secure Architectures** (30%)
2. **Design Resilient Architectures** (26%)
3. **Design High-Performing Architectures** (24%)
4. **Design Cost-Optimized Architectures** (20%)

---

## Study Plan (8-12 Weeks Recommended)

### Week 1-2: Foundation & Core Services
**Focus**: Understanding AWS basics and core compute/storage services

#### Topics:
- AWS Global Infrastructure (Regions, AZs, Edge Locations)
- AWS Account Setup & Billing
- IAM (Users, Groups, Roles, Policies)
- EC2 (Instance types, AMIs, EBS, Security Groups)
- S3 (Buckets, Objects, Storage Classes, Lifecycle Policies)
- VPC Basics (Subnets, Internet Gateway, Route Tables)

#### Study Resources:
- AWS Free Tier hands-on practice
- Create and launch EC2 instances
- Create S3 buckets and upload files
- Set up a basic VPC

#### Practice Questions: 50-100 questions

---

### Week 3-4: Networking & Security
**Focus**: Deep dive into networking and security services

#### Topics:
- VPC Advanced (NAT Gateway, VPC Peering, Transit Gateway)
- Security Groups vs NACLs
- CloudFront (CDN, Distributions, Origins)
- Route 53 (DNS, Routing Policies, Health Checks)
- WAF, Shield, GuardDuty
- KMS, Secrets Manager
- Certificate Manager

#### Study Resources:
- Build a multi-tier architecture with public/private subnets
- Configure CloudFront distribution
- Set up Route 53 hosted zone
- Practice with security services

#### Practice Questions: 100-150 questions

---

### Week 5-6: Databases & Data Services
**Focus**: Database services and data management

#### Topics:
- RDS (Multi-AZ, Read Replicas, Backups, Snapshots)
- Aurora (Serverless, Global Database, Backups)
- DynamoDB (Tables, Indexes, Streams, Global Tables)
- ElastiCache (Redis, Memcached)
- Redshift (Data Warehousing)
- Database Migration Service (DMS)

#### Study Resources:
- Create RDS instances with Multi-AZ
- Set up DynamoDB tables with Global Secondary Indexes
- Practice with ElastiCache
- Understand backup and restore procedures

#### Practice Questions: 100-150 questions

---

### Week 7-8: Application Services & Integration
**Focus**: Application services and serverless architecture

#### Topics:
- Lambda (Functions, Event Sources, Layers, Versions)
- API Gateway (REST APIs, WebSocket APIs, Authorizers)
- SQS (Standard, FIFO, Dead-Letter Queues)
- SNS (Topics, Subscriptions, Fan-out)
- EventBridge (Event Bus, Rules)
- Step Functions (State Machines)
- ECS & EKS (Container Services)
- Elastic Beanstalk

#### Study Resources:
- Build serverless applications with Lambda + API Gateway
- Create SQS queues and SNS topics
- Deploy containers with ECS
- Practice with Step Functions

#### Practice Questions: 150-200 questions

---

### Week 9-10: Monitoring, Management & Governance
**Focus**: Operations and management services

#### Topics:
- CloudWatch (Metrics, Logs, Alarms, Dashboards)
- CloudTrail (API Logging, Compliance)
- CloudFormation (Templates, Stacks, Drift Detection)
- Systems Manager (Parameter Store, Session Manager)
- Config (Compliance, Configuration History)
- Organizations (Multi-account, SCPs)
- Trusted Advisor

#### Study Resources:
- Set up CloudWatch alarms and dashboards
- Create CloudFormation templates
- Use Systems Manager for EC2 management
- Practice with Organizations

#### Practice Questions: 100-150 questions

---

### Week 11-12: Cost Optimization & Final Review
**Focus**: Cost management and comprehensive review

#### Topics:
- Cost Explorer
- Budgets
- Reserved Instances & Savings Plans
- Spot Instances
- S3 Storage Classes optimization
- Data Transfer costs
- Right-sizing instances

#### Study Resources:
- Analyze costs with Cost Explorer
- Set up budgets
- Review all services from cheat sheet
- Take full-length practice exams

#### Practice Questions: 200-300 questions

---

## Key Topics by Domain

### Domain 1: Design Secure Architectures (30%)

#### Identity and Access Management
- IAM users, groups, roles, and policies
- Identity federation (SAML, OIDC)
- MFA implementation
- Cross-account access
- IAM best practices

#### Data Protection
- Encryption at rest (KMS, CloudHSM)
- Encryption in transit (SSL/TLS)
- S3 encryption options
- EBS encryption
- RDS encryption
- Secrets Manager

#### Infrastructure Protection
- VPC security (Security Groups, NACLs)
- WAF (Web Application Firewall)
- Shield (DDoS protection)
- GuardDuty (threat detection)
- Inspector (vulnerability assessment)
- Macie (data security)

#### Detection and Response
- CloudTrail (audit logging)
- CloudWatch (monitoring)
- Config (compliance)
- Incident response procedures

**Practice Focus**: Security scenarios, access control, encryption requirements

---

### Domain 2: Design Resilient Architectures (26%)

#### Reliability and Availability
- Multi-AZ deployments
- Multi-region architectures
- Auto Scaling (EC2, ECS, DynamoDB)
- Load balancing (ALB, NLB, CLB)
- Health checks and monitoring

#### Disaster Recovery
- Backup strategies
- RTO and RPO requirements
- Pilot Light, Warm Standby, Multi-Site
- S3 Cross-Region Replication
- RDS Multi-AZ and Read Replicas
- DynamoDB Global Tables

#### High Availability Patterns
- Stateless application design
- Database replication
- Caching strategies (ElastiCache, CloudFront)
- Route 53 health checks and failover

**Practice Focus**: HA scenarios, disaster recovery planning, fault tolerance

---

### Domain 3: Design High-Performing Architectures (24%)

#### Compute Performance
- EC2 instance types selection
- Auto Scaling for performance
- Spot Instances for cost-effective scaling
- Container optimization (ECS, EKS)
- Lambda performance tuning

#### Storage Performance
- EBS volume types (gp3, io1, io2)
- EFS performance modes
- S3 performance optimization
- Storage tiering strategies

#### Network Performance
- CloudFront (CDN) for content delivery
- Direct Connect for dedicated connectivity
- VPC endpoints for private connectivity
- Placement Groups (Cluster, Spread, Partition)

#### Database Performance
- RDS performance optimization
- DynamoDB capacity planning
- ElastiCache for caching
- Read replicas for read scaling

**Practice Focus**: Performance optimization, caching strategies, network design

---

### Domain 4: Design Cost-Optimized Architectures (20%)

#### Cost-Effective Resources
- Right-sizing instances
- Reserved Instances and Savings Plans
- Spot Instances
- S3 storage classes
- Data lifecycle management

#### Cost Monitoring
- Cost Explorer
- Budgets and alerts
- Cost allocation tags
- Trusted Advisor recommendations

#### Cost Optimization Strategies
- Serverless architecture (Lambda)
- Auto Scaling
- S3 Intelligent-Tiering
- Data transfer cost optimization
- Database optimization (Aurora Serverless)

**Practice Focus**: Cost analysis, optimization recommendations, pricing models

---

## Study Resources

### Official AWS Resources
1. **AWS Training**: https://aws.amazon.com/training/
   - AWS Certified Solutions Architect - Associate (Digital) course
   - AWS Well-Architected Framework

2. **AWS Documentation**: https://docs.aws.amazon.com/
   - Service-specific documentation
   - Best practices guides
   - Architecture Center

3. **AWS Whitepapers**:
   - Overview of Amazon Web Services
   - Architecting for the Cloud: AWS Best Practices
   - AWS Well-Architected Framework
   - Amazon S3 Security Best Practices
   - Amazon VPC Connectivity Options

4. **AWS Exam Guide**: https://aws.amazon.com/certification/certified-solutions-architect-associate/

### Practice Exams
1. **AWS Official Practice Exam**: $20 USD
2. **Tutorials Dojo**: Comprehensive practice exams
3. **Whizlabs**: Practice tests and labs
4. **A Cloud Guru / Linux Academy**: Practice exams
5. **Jon Bonso (Tutorials Dojo)**: Highly recommended practice tests

### Video Courses
1. **A Cloud Guru**: AWS Solutions Architect Associate course
2. **Linux Academy**: Comprehensive training
3. **Udemy**: Stephane Maarek's course (highly rated)
4. **AWS re:Invent**: Session recordings on YouTube

### Hands-On Practice
1. **AWS Free Tier**: 12 months free tier access
2. **AWS Workshops**: https://workshops.aws/
3. **AWS Well-Architected Labs**: https://www.wellarchitectedlabs.com/
4. **Create your own projects**:
   - Multi-tier web application
   - Serverless application
   - CI/CD pipeline
   - Disaster recovery setup

### Study Communities
1. **Reddit**: r/AWSCertifications
2. **AWS Community**: AWS forums
3. **Study Groups**: Local meetups or online groups

---

## Study Tips

### 1. Hands-On Practice
- **Don't just read** - actually use AWS services
- Create accounts, launch services, break things, fix them
- Use AWS Free Tier extensively
- Build real projects

### 2. Understand the "Why"
- Don't memorize - understand concepts
- Know when to use each service
- Understand trade-offs between services
- Know cost implications

### 3. Focus on Scenarios
- Exam questions are scenario-based
- Practice reading scenarios carefully
- Identify requirements (cost, performance, security, availability)
- Choose the best solution, not just a correct one

### 4. Use Flashcards
- Create flashcards for:
  - Service names and purposes
  - Limits and quotas
  - Pricing models
  - Use cases
  - Integration patterns

### 5. Practice Exams Strategy
- Take practice exams under timed conditions
- Review incorrect answers thoroughly
- Understand why the correct answer is better
- Take multiple practice exams from different sources

### 6. Common Exam Patterns
- **Security**: Always choose the most secure option
- **Cost**: Consider cost when multiple valid options exist
- **High Availability**: Multi-AZ is often the answer
- **Scalability**: Auto Scaling is frequently needed
- **Monitoring**: CloudWatch is the default monitoring service

### 7. Time Management
- 130 minutes for 65 questions = ~2 minutes per question
- Don't spend too long on one question
- Flag difficult questions and return to them
- Review all answers if time permits

---

## Common Exam Scenarios

### Scenario 1: High Availability Web Application
**Requirements**: 
- 99.99% availability
- Auto-scaling
- Multi-AZ deployment
- Load balancing

**Solution Components**:
- Application Load Balancer (ALB) across multiple AZs
- Auto Scaling Group with EC2 instances
- RDS Multi-AZ for database
- CloudFront for static content
- Route 53 for DNS with health checks

### Scenario 2: Cost Optimization
**Requirements**:
- Reduce costs
- Maintain performance
- Predictable workloads

**Solution Components**:
- Reserved Instances for baseline capacity
- Spot Instances for flexible workloads
- S3 Intelligent-Tiering
- Right-sizing instances
- Cost allocation tags

### Scenario 3: Security Compliance
**Requirements**:
- Encrypt data at rest and in transit
- Audit all API calls
- Detect threats
- Compliance reporting

**Solution Components**:
- KMS for encryption
- CloudTrail for API logging
- GuardDuty for threat detection
- Config for compliance
- WAF for web protection

### Scenario 4: Disaster Recovery
**Requirements**:
- RTO: 1 hour
- RPO: 15 minutes
- Multi-region capability

**Solution Components**:
- Pilot Light or Warm Standby
- RDS Read Replicas in secondary region
- S3 Cross-Region Replication
- Route 53 failover routing
- CloudFormation for infrastructure

### Scenario 5: Serverless Architecture
**Requirements**:
- No server management
- Auto-scaling
- Event-driven
- Cost-effective

**Solution Components**:
- Lambda for compute
- API Gateway for APIs
- DynamoDB for database
- S3 for storage
- EventBridge for event routing
- Step Functions for orchestration

---

## Important Limits & Quotas to Remember

### EC2
- 5 VPCs per region (can be increased)
- 5 Elastic IPs per region
- 20 On-Demand instances per region (can be increased)

### S3
- 100 buckets per account (soft limit)
- 5TB object size limit
- 5,000 PUT/COPY/POST/DELETE requests per second per prefix

### RDS
- 40 DB instances per account (can be increased)
- 5 read replicas per master

### Lambda
- 15-minute execution timeout
- 10GB memory limit
- 512MB /tmp storage

### DynamoDB
- 25,000 read capacity units per table
- 25,000 write capacity units per table
- 400KB item size limit

---

## Exam Day Tips

### Before the Exam
1. **Get good sleep** the night before
2. **Arrive early** (if taking at test center) or test your setup (if online)
3. **Review key concepts** briefly, don't cram
4. **Have water** nearby
5. **Ensure stable internet** (if online)

### During the Exam
1. **Read questions carefully** - look for keywords
2. **Eliminate wrong answers** first
3. **Watch for absolutes** - "always", "never", "all", "none"
4. **Consider all requirements** - cost, security, performance, availability
5. **Flag difficult questions** and return to them
6. **Manage your time** - don't spend too long on one question

### After the Exam
- Results are typically available immediately
- Review your score report
- If you didn't pass, focus on weak domains
- If you passed, celebrate and plan your next certification!

---

## Post-Certification

### Maintain Your Certification
- Valid for 3 years
- Recertify before expiration or take a higher-level exam
- Stay updated with AWS services and best practices

### Next Steps
- **AWS Solutions Architect Professional** (SAP-C01)
- **AWS DevOps Engineer Professional** (DOP-C01)
- **AWS Security Specialty** (SCS-C01)
- **AWS Advanced Networking Specialty** (ANS-C00)

### Career Development
- Update your LinkedIn profile
- Add certification to your resume
- Join AWS user groups
- Contribute to AWS communities
- Build projects and share on GitHub

---

## Final Checklist Before Exam

- [ ] Completed hands-on practice with all major services
- [ ] Taken at least 3-5 full-length practice exams
- [ ] Scored 80%+ on practice exams consistently
- [ ] Reviewed all domains and understand weighting
- [ ] Memorized key service limits and quotas
- [ ] Understand common architecture patterns
- [ ] Know when to use each service
- [ ] Understand pricing models
- [ ] Reviewed AWS Well-Architected Framework
- [ ] Confident with scenario-based questions

---

**Good luck with your certification journey! Remember: understanding concepts is more important than memorization. Focus on hands-on practice and scenario-based learning.**
