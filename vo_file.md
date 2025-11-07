### Typical Microservices Architecture [1st day]

A microservices architecture breaks a large monolithic application into smaller,
independent services that communicate via APIs.
Each service handles a specific business capability (e.g., authentication, payments,
catalog, orders).

#### API Gateway  : 
Acts as the single entry point to all backend microservices. Handles
routing, authentication, rate limiting, caching, and protocol translation.
#### Service Registry / Discovery
Keeps track of active service instances and enables dynamic service
discovery. Tools: Consul, Eureka, etcd.
#### DNS 
Maps service names to IPs for internal and external access. Often
integrated with service discovery for microservices.
#### Load Balancer
Distributes incoming traffic across instances of a service to ensure high
availability and scalability. Can be hardware-based, software-based, or
cloud-managed (e.g., Nginx, AWS ELB).
#### Database per Service
Each microservice owns its database to maintain loose coupling. Can be
SQL (PostgreSQL, MySQL) or NoSQL (MongoDB, DynamoDB, Cassandra)
depending on requirements
#### SQL Databases
Structured data storage, supports transactions and complex queries.
Best for relational data and consistency needs
#### NoSQL Databases
Flexible schema, horizontal scalability, high throughput. Suitable for
unstructured data, caching, and fast lookups.
#### Synchronous Communication
Request-response communication between services, typically over
HTTP/REST or gRPC. Easy to implement but can increase latency
#### Asynchronous Communication
Event-driven communication via message brokers like Kafka, RabbitMQ,
or AWS SQS. Decouples services and improves scalability and resilience.
Handles async communication, message queues, pub/sub, and event
#### Message Broker 
streaming. Examples : Kafka, RabbitMQ, AWS SQS
#### Swagger/Open API
API documentation and contract generation. Helps teams understand
endpoints, request/response models, and test APIs easily.
#### Event Sync/Event Bus
Services publish events to an event bus (Kafka, NATS). Other services
subscribe to events for reactive workflows. Supports eventual
consistency.
#### Externalized Configs/Logs
Centralized configuration (e.g., Spring Cloud Config, Consul) and
externalized logs (ELK stack, CloudWatch) for easier management and
troubleshooting.
#### Monitoring/Tracing
Observability tools to track service health, performance, and errors.
Examples: Prometheus, Grafana, Jaeger, Zipkin.
#### Reporting/Analytics
Aggregates data from multiple services for business intelligence and
reporting. Often built on ELK, Redshift, Snowflake, or custom analytics
pipelines.

### DNS (Domain Name System)
DNS translates human-readable domain names (like myapp.com) into IP addresses (like
192.168.1.2).
#### How It Works
1. Client requests myapp.com
2. DNS resolver queries:
Root Server → TLD Server (.com) → Authoritative Server
3. Returns IP address (e.g., 54.12.32.18)
4. Browser connects to that IP.
In Cloud Context
Services like AWS Route 53, Azure DNS, or Cloudflare manage DNS zones with load balancing , failover and latency-based routing

### Load Balancers 
A load balancer (LB) evenly distributes incoming requests among multiple backend servers to ensure:
High availability
Fault tolerance
Scalability

##### Types of Load Balancers
Type      -     Operates On       -    Example       -      Use Case
L4(Transport) -   TCP/UDP         -    AWS NLB,HAProxy   - Fast, for network-level routing
L7(Application) - HTTP/HTTPS     -     AWS ALB, Nginx,Traefik   -  Smarter, inspects URLs, headers,cookies


##### Features
Health checks
Sticky sessions
SSL termination
Auto-scaling integration

### Synchronous vs Asynchronous Communication
Synchronous - caller waits for response uses REST API calls
Asynchronous - caller sends message and continues uses Message Queue
SYNC: Client → Service A → waits → Response
ASYNC: Client → Service A → sends to Queue → Service B processes later
### SQL vs NoSQL Databases
SQL : Tables, rows, columns
NoSQL : Key-value, Document, Graph, Wide-column

Microservices often use both, depending on the service’s need 

### API Gateway
An API Gateway sits between the client and backend services.
Routing - Direct requests to proper microservice
Authentication / Authorization - Validate tokens (OAuth2, JWT)
Rate Limiting & Throttling - Protect from overload
Request Transformation - Modify headers, URLs, or payloads
Caching - Improve response speed
Monitoring / Logging - Centralized request tracing
##### Popular Gateways
AWS API Gateway
Kong
Nginx
Istio (in service mesh)
Apigee (Google Cloud)

### Externalizing Logs
##### Why Externalize?
Each microservice runs in containers/pods — their local logs vanish when the container
restarts.
So logs are centralized in an external system
###### Benefits
Unified view of system behavior
Easier debugging & auditing
Log-based alerting

### 12-Factor Apps
A design philosophy for building scalable, cloud-ready microservices.
1. Codebase - One codebase tracked in version control, many deploys
2. Dependencies - Explicitly declare via dependency manager (pip, npm)
3. Config - Store in environment variables, not code
4. Backing Services - Treat DBs, queues, caches as attached resources
5. Build, Release, Run - Strictly separate stages
6. Processes - Execute app as stateless processes
7. Port Binding - Expose services via port binding
8. Concurrency - Scale out via process model
9. Disposability - Fast startup/shutdown
10. Dev/Prod Parity - Keep environments similar
11. Logs - Treat logs as event streams
12. Admin Processes - Run admin tasks as one-off processes
These principles ensure portability, scalability, and resilience — ideal for microservices,
containers and Kubernetes

##  DevOps?
DevOps is a set of practices, cultural philosophies, and tools that combine software
development (Dev) and IT operations (Ops) to deliver applications and services
faster more reliably.
### Key Idea:
Break silos between development and operations teams.
Automate repetitive tasks.
Ensure continuous delivery of high-quality software.
### Characteristics of DevOps:
Collaboration between developers and operations.
Continuous integration, testing, and deployment.
Focus on automation, monitoring, and feedback loops.

### Example:
Without DevOps: Developers finish code → throw it to operations → deployment fails →
long bug-fix cycles.
With DevOps: Developers p ush code → automated CI/CD pipeline tests and deploys →
faster, reliable releases.

### Why Do You Need DevOps?
Organizations adopt DevOps to:
1. Accelerate Delivery:
Reduce release cycles from months to days or hours.
Example: Deploying new features weekly instead of quarterly.
2. Improve Collaboration:
Developers and operations share responsibilities.
Example: Both teams maintain infrastructure as code.
3. Increase Reliability:
Automated testing and monitoring reduce production errors.
Example: CI pipelines catch bugs before deployment.
4. Automate Repetitive Tasks:
Builds, deployments, and environment setup are automated.
Example: Using Jenkins or GitHub Actions to deploy code automatically.
5. Enhance Scalability & Flexibility:
Cloud-native practices allow applications to scale dynamically.
Example: Kubernetes manages containerized app scaling automatically.
6. Foster Continuous Improvement:
Monitoring feedback leads to better performance, security, and user
experience.

### DevOps Lifecycle
Software Development LifeCycle
Design -> Implementation -> Testing -> Evolution -> Requirement Analysis
code -> Build -> Test -> Release -> Deploy -> Operate -> Monitor -> Plan


Stage  - Description - Tools Used
Plan -  Requirement gathering, task planning - Jira, Trello, Confluence
Code - Writing application code, unit test etc. - Git, GitHub, GitLab
Build - Compile code and create deployable artifacts - Maven, Gradle, npm, Dockerfile
Test - Automated testing for quality assurance - Selenium,JUnit pytest
Release - Package and release code - Jenkins, GitLab CI/CD, CircleCI
Deploy - Deploy to staging/production - Kubernetes, Docker, Ansible, Helm,Kustomize
Operate - Manage infrastructure and monitor apps - AWS CloudWatch, Prometheus, ELK
Monitor - Track performance and collect
feedback - Grafana, Nagios, Datadog
Key Point: DevOps is not linear — it’s continuous and iterative. Feedback from
monitoring loops back into planning and coding

### DevOps Principle 
DevOps is guided by several principles:
1. Culture of Collaboration:
Dev and Ops work together throughout the lifecycle.
2. Automation:
Automate builds, tests, deployments, and infrastructure provisioning.
3. Continuous Integration & Continuous Delivery (CI/CD):
Integrate code frequently and deploy continuously.
4. Measurement:
Track performance metrics, deployment frequency, error rates, and system
health.
5. Sharing Knowledge:
Encourage team learning and transparency.
6. Infrastructure as Code (IaC):
Manage infrastructure declaratively using code (Terraform, Ansible).
7. Monitoring and Feedback:
Continuous feedback helps improve processes and application reliability.

### Conclusion
DevOps bridges development and operations for faster, reliable software delivery.
Why DevOps: Faster delivery, collaboration, automation, monitoring, continuous
improvement.
Lifecycle: Plan → Code → Build → Test → Release → Deploy → Operate → Monitor
(iterative).
Principles: Collaboration, automation, CI/CD, measurement, sharing, IaC,
monitoring.
Practices: CI/CD, automated testing, IaC, monitoring, configuration management.
Tools: Git, Jenkins, Docker, Kubernetes, Terraform, Prometheus, Grafana, Ansible.
DevOps is a mindset, methodology, and tool ecosystem — mastering it
improves software quality, delivery speed, and team collaboration.

### AWS Fundamentals
What is a Region?
An AWS Region is a geographically isolated area that contains multiple Availability
Zones (AZs).
Each region is designed to be independent, providing data sovereignty, fault
tolerance, and low latency.
Example Regions:
Region Name Code Location
US East (N. Virginia) us-east-1 North America
Each region has its own set of resources, like EC2 instances, RDS databases, and
S3 buckets
Availability Zones (AZs)
Each Region has multiple Availability Zones (usually 2–6).
An AZ is a physically separate datacenter (or group of datacenters) connected via
low-latency links.
Example:
Region: ap-south-1
└── ap-south-1a
└── ap-south-1b
└── ap-south-1c
VPC (Virtual Private Cloud) Overview
Inside each Region, you create a VPC — an isolated virtual network
for your AWS resources. You can create multiple VPC in a region.
A VPC lets you define:
IP address ranges (CIDR blocks)
Subnets
Route tables
Internet Gateways
Security groups / NACLs
Subnets in AWS
What is a Subnet?
A Subnet is a smaller network segment inside your VPC.
Each Subnet belongs to exactly one Availability Zone.
Subnets divide the VPC into logical groups (e.g., public vs private).
You can attach routing rules to control internet access.

AWS Fields that appear while creating ec2 instances
1. Name & Tags
Name: A tag where key = Name and value = whatever you choose. It helps you
identify the instance later. Optional but strongly recommended. AWS
Documentation+1
Additional Tags: You can add other key/value tags (for example,
Environment=Production, Role=WebServer, etc.). These help with
organization, cost-allocation, automation. AWS Documentation
2. Application & OS Images (AMI)
AMI: The Amazon Machine Image you choose. This contains the OS (e.g., Amazon
Linux, Ubuntu, Windows) + possibly applications or configurations. AWS
Documentation+1
Free Tier eligible: If you are in the Free Tier, you’ll want to select an AMI marked as
Free Tier eligible. AWS Documentation+1
Quick Start / Marketplace / Community: There are categories: quick-start OS
images, Marketplace images (paid or free), community/shared AMIs. AWS
Documentation
3. Instance Type
Instance type: Determines the hardware configuration: number of vCPUs, amount of
RAM, network performance, etc. Example: t3.micro, m5.large, etc. Amazon Web
Services, Inc.+1
You choose the type based on your workload (CPU bound vs memory bound vs
general purpose).
Free Tier often restricts to small instance types like t2.micro or t3.micro
depending on date/account. AWS Documentation+1
4. Key Pair (Login)
Key pair name: You can choose an existing key pair or create a new one. This is
especially for SSH login (Linux) or RDP (Windows).
If you proceed without a key pair (not recommended for production), you may have
no way to connect securely. AWS Documentation+1
5. Network Settings
This section covers how your instance fits into your network (VPC, subnet, security
group, public IP, etc).
VPC / Subnet: Choose which VPC (virtual private cloud) and subnet the instance will
be launched into.
Auto-assign Public IP: Whether the instance gets a public IPv4 address at launch
(makes it reachable from the internet). Default differs for default vs non-default
subnet. AWS Documentation
Security Group(s): Virtual firewall rules for inbound/outbound traffic to/from the
instance.
Network interfaces / secondary interfaces: You may optionally attach additional
network interfaces (advanced).
Subnet type (public/private) will determine accessibility and routing.
6. Configure Storage
Root volume + additional volumes: The AMI defines a base/root volume; you can
add more (EBS volumes) or use instance store volumes depending on instance type.
AWS Documentation
Volume Type: For EBS you might choose types like gp3, gp2, io1, io2, st1, etc.
These differ in performance, cost, IOPS. AWS Documentation
Size (GiB): You specify the size of each volume.
IOPS / Throughput: For certain volume types (io1,io2,gp3) you may need to
specify IOPS (for high performance) and throughput. AWS Documentation
Delete on termination: Whether the volume (especially root) is deleted when the
instance is terminated. Helps avoid orphan volumes/cost. AWS Documentation
Encryption: Whether the volume is encrypted; if yes, which KMS key to use. AWS
Documentation
Device name: Which device the volume will appear as inside the OS (e.g.,
/dev/xvda, /dev/sdb).
7. Advanced Details
These are optional fields but often very important—especially for production
deployments. According to the AWS docs, this section contains many parameters. AWS
Documentation Some of the key fields include:
IAM instance profile: The IAM role that will be associated with the instance. Grants
permissions to the instance (for example, to read/write to S3, access other AWS
services) via the role. AWS Documentation
Shutdown behavior: Choose whether when you shut down the instance (from within
the OS) the instance will stopor terminate.
Enable termination protection: Prevents accidental termination of the instance by
users via console/CLI; you must disable it before termination. AWS Documentation
Monitoring (detailed CloudWatch monitoring): By default, EC2 sends metrics to
CloudWatch every 5 minutes; you can enable detailed monitoring for 1-minute
intervals (incurs cost). AWS Documentation
Placement group: If you want your instance in a specific placement group
(clustered/hpc/partition) for network performance or fault isolation.
Tenancy: Default shared hardware or dedicated host/dedicated instance. You might
choose “Dedicated” if you need hardware isolation.
User data: A script or cloud-init content that runs at launch to configure the instance
(install packages, bootstrap, etc).
Elastic GPU / GPU & FPGA options: If supported, you may choose GPU/accelerated
hardware.
Network performance optimization: Options such as enhanced networking (ENA),
SR-IOV support, etc.
Boot mode: UEFI vs legacy BIOS etc (for some OS/hardware combinations).
Metadata options / IAM instance metadata service version & restrictions: You
can configure the version and use of Instance Metadata Service (IMDS) to improve
security.
License options: For certain OS or software you may specify license types.
Tag specifications at launch: Tags for the instance, volumes, network interfaces,
etc.
