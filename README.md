# VEGAH DevOps Job Manager

A containerized job-processing application deployed on AWS EC2 using Docker Compose, GitHub Actions and GitHub Container Registry (GHCR).

The application allows users to submit background jobs through a web interface. Jobs are queued using Redis and BullMQ, processed by a dedicated Node.js worker, and their results are stored in PostgreSQL.

- **Cloud Provider:** AWS EC2
- **Container Registry:** GitHub Container Registry (GHCR)

## Contents

- [Disaster Recovery (Round 2)](#disaster-recovery-round-2)
- [Technology Stack](#technology-stack)
- [Architecture Diagram](#architecture-diagram)
- [Application Workflow](#application-workflow)
- [Project Structure](#project-structure)
- [Run the Project with Docker Compose](#run-the-project-with-docker-compose)
- [API Endpoints](#api-endpoints)
- [AWS EC2 Deployment](#aws-ec2-deployment)
- [CI/CD Pipeline](#cicd-pipeline)
- [Docker Compose Services](#docker-compose-services)
- [Verification and Troubleshooting](#verification-and-troubleshooting)
- [Security Considerations](#security-considerations)
- [Future Improvements](#future-improvements)

## Disaster Recovery (Round 2)

Cross-region disaster recovery for the whole stack. If the primary region or host is lost, traffic fails over to a warm standby in a second AWS region with minimal downtime and no PostgreSQL data loss. The DR site is provisioned with Terraform and operated with Bash scripts and a systemd watchdog.

### Measured results (drill on 14 Nov 2026)

| Metric | Target | Measured |
|---|---|---|
| **RPO** (data loss) | 0 for PostgreSQL | **0**. A snapshot of 31 job IDs was taken before the outage; after failover 31 were present, 0 missing (`verify-data.sh compare`). Synchronous replication was on |
| **RTO** (downtime at the public URL) | <= 5 min | **about 65 s** (last successful probe 09:07:41 IST, first successful probe 09:08:48 IST, `measure-rto.sh`) |
| Failover on the DR host | | 63 s from the first failed health check to the app healthy: detection 3 x 5 s, fencing of the old primary about 37 s, promotion 16 s |

Drill setup: Mumbai primary (`ap-south-1`), Singapore DR (`ap-southeast-1`), synchronous replication, watchdog threshold 3 x 5 s, Route 53 TTL 30 s, health check 10 s x 3. All primary containers were killed. The DR watchdog detected the failure, fenced (stopped) the Mumbai instance through the AWS API, promoted PostgreSQL and Redis, and started the application tier. New jobs were created and completed on the DR site.

### DR architecture

```mermaid
flowchart TB
    U[Users] --> R53["Route 53 failover DNS<br/>health check: GET /api/health (10s x 3)"]
    R53 -->|healthy| P
    R53 -.->|primary unhealthy| D
    subgraph P["PRIMARY - ap-south-1 (Mumbai) EC2"]
      PN[Nginx] --> PF[Next.js] --> PB[NestJS]
      PB --> PPG[("PostgreSQL primary")]
      PB --> PR[("Redis master (AOF)")]
      PW[Worker] --> PPG
      PW --> PR
    end
    subgraph D["DR - ap-southeast-1 (Singapore) EC2 (Terraform)"]
      DPG[("PostgreSQL hot standby")]
      DR[("Redis replica")]
      DAPP["App tier: started on failover"]
      WD[watchdog + failover.sh]
    end
    PPG -- "streaming replication (TLS, slot, sync optional)" --> DPG
    PR -- "REPLICAOF (password)" --> DR
    DPG -- "hourly pg_dump" --> S3[("S3 backups (DR region)")]
    DR -- "hourly RDB snapshot" --> S3
    WD -. "polls primary /api/health" .-> PN
```

### How it works

| Layer | Mechanism |
|---|---|
| PostgreSQL | Physical streaming replication to a hot standby in the DR region, TLS-encrypted, with a replication slot (no WAL gaps). Optional synchronous commit for RPO = 0 |
| Redis / BullMQ | `appendonly yes` on the master; the DR host runs `REPLICAOF` the master, so queued jobs are replicated |
| Persistent volumes | `postgres_data` and `redis_data` are the only stateful volumes. Both are replicated live and backed up hourly to S3 (DR region, versioned, encrypted, 14-day lifecycle) |
| Traffic routing | Route 53 failover records (PRIMARY with health check, SECONDARY = DR host), TTL 30 s |
| Failover trigger | The DR `watchdog` (systemd) polls the primary. When the failure threshold is reached it runs `failover.sh`. Set `AUTO_FAILOVER=false` for manual approval |
| Fencing | Before promotion, `fence-primary.sh` stops the old primary EC2 instance through the AWS API and verifies it is stopped, which prevents split-brain |
| Infrastructure as Code | Terraform (`terraform/`): DR security group, EC2 + Elastic IP, IAM role, S3 backup bucket, Route 53 health check and records, and security-group rules on the primary |
| Orchestration | `scripts/` (setup, failover, failback, verification, measurement) and the manual GitHub Actions workflow `DR Drill` |

The overlays in `dr/` are selected with `COMPOSE_FILE` in each host's `.env`, so the existing CI/CD deployment (`docker compose up -d`) keeps working on the primary.

### Failover flow

1. The watchdog on the DR host counts consecutive failed health checks of the primary.
2. At the threshold it calls `failover.sh`.
3. `fence-primary.sh` stops the Mumbai instance and verifies the stopped state.
4. `promote.sh` promotes the PostgreSQL standby (`pg_promote`), promotes the Redis replica (`REPLICAOF NO ONE`) and refreshes the application images.
5. The application tier (backend, worker, frontend, Nginx) starts on the DR host and the health endpoint is verified.
6. Route 53 serves the DR address while the primary health check is failing.

### Failback flow

`scripts/failback.sh` moves production back to the original primary without data loss. Run it once per failover, after the original host is reachable again:

1. Re-seed the original primary as a standby of the DR host.
2. Wait for replication lag = 0.
3. Stop the DR application tier (short write freeze).
4. Wait for lag = 0 again.
5. Promote the original primary and start its full stack.
6. Re-seed the DR host as a standby of the original primary.

### DR scripts

| Script | Purpose |
|---|---|
| `scripts/gen-pg-certs.sh` | Generate the self-signed TLS certificate used for replication |
| `scripts/primary-enable-replication.sh` | Enable replication on the primary (role, slot, `pg_hba.conf`, overlay) |
| `scripts/enable-sync-replication.sh` | Switch synchronous replication `on` or `off` |
| `scripts/dr-setup.sh` | Build the standby on the DR host, pre-pull images, install backup cron and watchdog |
| `scripts/watchdog.sh` | Monitor the primary and trigger failover |
| `scripts/failover.sh` | Failover entrypoint: fence, promote, verify |
| `scripts/fence-primary.sh` | Stop and verify the old primary instance |
| `scripts/promote.sh` | Promote the local PostgreSQL and Redis and start the app tier |
| `scripts/reseed-standby.sh` | Turn a host into a standby of another host (wipes local data) |
| `scripts/failback.sh` | Orchestrate the return to the original primary |
| `scripts/lag-zero.sh` | Exit 0 when the standby is fully caught up |
| `scripts/backup-to-s3.sh` | Hourly PostgreSQL dump and Redis snapshot to S3 |
| `scripts/simulate-outage.sh` | Kill the primary stack for the drill |
| `scripts/seed-jobs.sh` | Create test jobs through the public API |
| `scripts/verify-data.sh` | Snapshot job IDs and compare them after failover |
| `scripts/measure-rto.sh` | Probe the public URL and report the downtime |
| `scripts/lib.sh` | Shared helpers |

### Deploy the DR site

Full step-by-step instructions are in [docs/RUNBOOK.md](docs/RUNBOOK.md). In short:

```bash
# 1. Provision the DR infrastructure (laptop)
cd terraform
cp terraform.tfvars.example terraform.tfvars   # fill in your values
terraform init
terraform plan
terraform apply

# 2. Enable replication on the primary
./scripts/primary-enable-replication.sh <DR_PUBLIC_IP> <PRIMARY_PUBLIC_IP>

# 3. Build the standby on the DR host
./scripts/dr-setup.sh

# 4. Zero-data-loss mode (on the primary)
./scripts/enable-sync-replication.sh on
```

Fencing needs `PRIMARY_INSTANCE_ID` and `PRIMARY_AWS_REGION` in the DR host's `.env`. Terraform grants the DR instance role `ec2:StopInstances` for that single instance only, plus `ec2:DescribeInstances`. See `.env.example` for all DR variables.

### Run a disaster drill

```bash
# laptop
bash scripts/seed-jobs.sh http://<APP_URL> 5
bash scripts/verify-data.sh snapshot http://<APP_URL>
bash scripts/measure-rto.sh http://<APP_URL>/api/health

# primary host
./scripts/simulate-outage.sh

# laptop, after recovery
bash scripts/verify-data.sh compare http://<APP_URL>
```

### DR security

- Replication uses `hostssl` + `scram-sha-256`, limited to the two host IPs. Security groups allow 5432 and 6379 only from the peer host's IP.
- Redis requires a password. Secrets live only in each host's `.env` (never in Terraform or Git).
- DR EC2: IMDSv2 only, encrypted EBS, SSH restricted to the administrator's IP. The S3 bucket is private, encrypted and versioned.
- Limitation: certificates are self-signed and not verified (`sslmode=require`: encrypted, not authenticated). Production would use VPC peering or PrivateLink, or `verify-full`.

### DR limitations and next steps

- Single instance per region (no high availability inside a region).
- Redis replication is asynchronous. A job accepted in the last milliseconds before a crash exists in PostgreSQL (status `WAITING`) but may be missing from the replicated queue. PostgreSQL is the source of truth, and such jobs can be re-queued with: `SELECT id, task FROM jobs WHERE status = 'WAITING' AND created_at < now() - interval '1 minute';`
- Jobs that were `PROCESSING` at crash time are recovered by BullMQ's stalled-job handling.
- Failover is triggered by a single observer (the DR host). A cross-region network partition could cause a false failover. Mitigation: `AUTO_FAILOVER=false` for manual approval, or add a quorum witness.
- Fencing aborts the failover if the AWS API call fails. This is a deliberate safety choice.
- Managed alternatives for production: RDS cross-region read replica or Aurora Global Database, ElastiCache Global Datastore, ALB with Global Accelerator.

### DR documentation

| Doc | Content |
|---|---|
| [docs/DR.md](docs/DR.md) | Architecture, RTO/RPO, security, limitations |
| [docs/RUNBOOK.md](docs/RUNBOOK.md) | Setup, disaster drill, failover, failback, troubleshooting |
| [terraform/](terraform/) | DR infrastructure as code |
| [scripts/](scripts/) | Failover, failback, verification, RTO measurement |

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | Next.js |
| Backend | NestJS |
| Database | PostgreSQL 16 |
| Queue | Redis 7 |
| Background Processing | BullMQ, Node.js |
| Containerization | Docker, Docker Compose |
| Reverse Proxy | Nginx |
| CI/CD | GitHub Actions |
| Container Registry | GitHub Container Registry |
| Cloud Infrastructure | AWS EC2 (Ubuntu) |

## Architecture Diagram

```mermaid
flowchart TB
    U["User / Browser"]
    N["Nginx Reverse Proxy<br/>Port 80"]
    F["Next.js Frontend<br/>Port 3000"]
    B["NestJS Backend API<br/>Port 3001"]
    R[("Redis<br/>BullMQ Queue")]
    W["Background Worker"]
    P[("PostgreSQL 16<br/>Persistent Volume")]

    U -->|"HTTP"| N
    N --> F
    F -->|"API requests"| B
    B -->|"Create job"| R
    B -->|"Save job"| P
    R -->|"Consume queued job"| W
    W -->|"Update job status/result"| P
    F -->|"Poll job status"| B

    subgraph AWS["AWS EC2 - Ubuntu"]
        N
        F
        B
        R
        W
        P
    end
```



## Architecture & CI/CD Pipeline

![VEGAH Architecture and CI/CD Pipeline](./architecture.png)

### CI/CD Architecture

```mermaid
flowchart LR
    A["Developer"] -->|"Git push to main"| G["GitHub Repository"]
    G --> H["GitHub Actions"]
    H --> B["Build Frontend Image"]
    H --> C["Build Backend Image"]
    H --> D["Build Worker Image"]
    B --> E["Push SHA-tagged Images"]
    C --> E
    D --> E
    E --> R["GitHub Container Registry"]
    R -->|"SSH deployment after successful builds"| EC2["AWS EC2"]
    EC2 --> P["Docker Compose Pull & Restart"]
    P --> V["Health Check"]
```

## Application Workflow

1. The user opens the application through the public EC2 endpoint.
2. Nginx receives the HTTP request and forwards it to the Next.js frontend.
3. The user submits a task through the frontend.
4. The frontend sends the request to the NestJS backend API.
5. The backend creates a job record in PostgreSQL and adds the job to the Redis/BullMQ queue.
6. The background worker consumes the queued job.
7. The worker updates the job status and saves the processing result in PostgreSQL.
8. The frontend polls the backend API and displays the updated job status and result.

### Job Status Flow

`WAITING → PROCESSING → COMPLETED`

If processing fails, the job can be marked `FAILED`.

## Project Structure

```text
aws-multi-region-disaster-recovery/
│
├── .github/
│   └── workflows/
│       ├── deploy.yml          # CI/CD pipeline
│       └── dr-drill.yml        # Manual DR drill workflow
│
├── backend/
│   ├── Dockerfile
│   └── src/
│
├── database/
│   └── init.sql
│
├── docs/
│   ├── DR.md                   # DR architecture, RTO/RPO
│   └── RUNBOOK.md              # DR runbook
│
├── dr/
│   ├── compose.primary.yml     # Primary overlay (replication settings)
│   ├── compose.standby.yml     # DR host overlay (standby)
│   ├── standby-entrypoint.sh
│   └── dr-watchdog.service
│
├── frontend/
│   ├── Dockerfile
│   └── src/
│
├── nginx/
│   └── default.conf
│
├── scripts/                    # Failover, failback, verification scripts
│
├── terraform/                  # DR infrastructure as code
│
├── worker/
│   ├── Dockerfile
│   └── worker.js
│
├── .env.example
├── .gitignore
├── architecture.png
├── docker-compose.yml
└── README.md
```

## Prerequisites

Install the following tools before running the project:

- Git
- Docker Engine
- Docker Compose v2
- GitHub account (for accessing the repository and GHCR images)

For AWS deployment:

- AWS account
- Ubuntu EC2 instance
- SSH key pair
- EC2 Security Group allowing SSH and HTTP traffic

## Run the Project with Docker Compose

### 1. Clone the repository

```bash
git clone https://github.com/Prabhas55/aws-multi-region-disaster-recovery.git

cd aws-multi-region-disaster-recovery
```

### 2. Configure environment variables

Create a `.env` file in the project root.

```bash
nano .env
```

Example template (replace the placeholder values with credentials matching your backend and worker database configuration):

```env
POSTGRES_USER=vegah_user
POSTGRES_PASSWORD=replace_with_a_strong_password
POSTGRES_DB=vegah_db

DB_USER=vegah_user
DB_PASSWORD=replace_with_a_strong_password
DB_NAME=vegah_db
```

Use the same database credentials for PostgreSQL, backend and worker. Check the backend and worker configuration if your application uses different environment variable names.

**Important:** Never commit `.env` or real credentials to GitHub.

### 3. Build and start the containers

```bash
docker compose up -d --build
```

### 4. Check container status

```bash
docker compose ps
```

### 5. View application logs

```bash
docker compose logs -f
```

View individual service logs:

```bash
docker compose logs -f backend
docker compose logs -f frontend
docker compose logs -f worker
docker compose logs -f postgres
docker compose logs -f redis
docker compose logs -f nginx
```

### 6. Access the application

Open:

```text
http://localhost
```

Nginx listens on port 80 and routes requests to the frontend.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Check backend health through Nginx |
| POST | `/api/jobs` | Submit a new background job |
| GET | `/api/jobs` | Retrieve jobs |
| GET | `/api/jobs/:id` | Retrieve a job by ID |

### Submit a Job

```bash
curl -X POST http://localhost/api/jobs \
  -H "Content-Type: application/json" \
  -d '{"task":"Test background job processing"}'
```

Example response:

```json
{
  "id": "YOUR-JOB-ID",
  "task": "Test background job processing",
  "status": "WAITING",
  "message": "Job submitted successfully"
}
```

### Check Job Status

Replace `YOUR-JOB-ID` with the ID returned by the previous request.

```bash
curl http://localhost/api/jobs/YOUR-JOB-ID
```

Example completed response:

```json
{
  "id": "YOUR-JOB-ID",
  "task": "Test background job processing",
  "status": "COMPLETED",
  "result": "Successfully processed task: Test background job processing"
}
```

### Check Application Health

```bash
curl http://localhost/api/health
```

## AWS EC2 Deployment

The application is deployed on an Ubuntu EC2 instance using Docker Compose.

### 1. Launch an EC2 instance

Create an Ubuntu EC2 instance and configure its Security Group:

| Type | Port | Source |
|---|---:|---|
| SSH | 22 | Your trusted public IP |
| HTTP | 80 | 0.0.0.0/0 |

Do not expose PostgreSQL port 5432 or Redis port 6379 publicly. (With the Round-2 DR setup, these ports are opened only to the peer host's IP address, `/32`; see [Disaster Recovery](#disaster-recovery-round-2).)

### 2. Connect to EC2

From your local terminal:

```bash
ssh -i your-key.pem ubuntu@YOUR_EC2_PUBLIC_IP
```

### 3. Install Docker

Install Docker Engine and the Docker Compose plugin using the official Docker installation instructions for Ubuntu.

Verify the installation:

```bash
docker --version
docker compose version
```

### 4. Clone the repository

```bash
git clone https://github.com/Prabhas55/aws-multi-region-disaster-recovery.git

cd aws-multi-region-disaster-recovery
```

### 5. Configure the environment

Create the `.env` file and configure the required PostgreSQL and application credentials.

```bash
nano .env
```

### 6. Authenticate with GHCR

If the images are private, create a GitHub token with package read permission and log in:

```bash
echo "YOUR_GHCR_TOKEN" | docker login ghcr.io \
  -u YOUR_GITHUB_USERNAME \
  --password-stdin
```

Do not paste tokens into scripts, commit them, or share them in logs.

### 7. Start the application

```bash
docker compose up -d --build
```

For subsequent CI/CD deployments, the workflow pulls the published images and runs Docker Compose without rebuilding on EC2.

### 8. Verify the deployment

```bash
docker compose ps
```

Check the health endpoint:

```bash
curl http://localhost/api/health
```

Open the application using:

```text
http://YOUR_EC2_PUBLIC_IP
```

## CI/CD Pipeline

GitHub Actions automates the image build, publishing and deployment process.

Workflow file:

```text
.github/workflows/deploy.yml
```

### Pipeline Stages

1. **Source:** A developer pushes code to the `main` branch.
2. **Build:** GitHub Actions builds separate Docker images for the frontend, backend and worker.
3. **Publish:** Images are pushed to GitHub Container Registry.
4. **Tagging:** Images are tagged with the Git commit SHA and `latest`.
5. **Deploy:** After all image builds succeed, GitHub Actions connects to AWS EC2 over SSH.
6. **Pull:** EC2 authenticates with GHCR and pulls the new images.
7. **Restart:** Docker Compose recreates the application containers using the new images.
8. **Verify:** The deployment workflow checks the backend health endpoint.

### Container Images

```text
ghcr.io/prabhas55/vegah-frontend
ghcr.io/prabhas55/vegah-backend
ghcr.io/prabhas55/vegah-worker
```

### GitHub Actions Secrets

Configure the following repository secrets under:

`GitHub Repository → Settings → Secrets and variables → Actions`

| Secret | Purpose |
|---|---|
| `EC2_HOST` | EC2 public IP or hostname |
| `EC2_USER` | SSH deployment username |
| `EC2_SSH_KEY` | EC2 private SSH key |
| `GHCR_TOKEN` | Token used by EC2 to pull GHCR images |

The workflow uses GitHub's `GITHUB_TOKEN` to publish container images.

The deployment job depends on the successful completion of the image-build job. Therefore, failed image builds prevent deployment.

## Docker Compose Services

| Service | Image / Technology | Purpose |
|---|---|---|
| frontend | Next.js application | User interface |
| backend | NestJS application | REST API |
| worker | Node.js + BullMQ | Background job processing |
| postgres | PostgreSQL 16 Alpine | Persistent job storage |
| redis | Redis 7 Alpine | Job queue |
| nginx | Nginx 1.27 Alpine | Reverse proxy |

### Reliability Features

- Docker health checks for PostgreSQL, Redis, backend, frontend and Nginx.
- Service dependencies use health conditions where configured.
- PostgreSQL data is stored in a named Docker volume.
- Containers use restart policies.
- Internal services communicate over a Docker bridge network.
- Frontend and backend are not directly exposed as public host ports.

## Verification and Troubleshooting

### Check all containers

```bash
docker compose ps
```

### Check worker activity

```bash
docker compose logs --tail=50 worker
```

### Check backend logs

```bash
docker compose logs --tail=50 backend
```

### Check database logs

```bash
docker compose logs --tail=50 postgres
```

### Restart services

```bash
docker compose restart
```

### Stop the application

```bash
docker compose down
```

The named PostgreSQL volume is retained when using `docker compose down`. Avoid `docker compose down -v` unless you intentionally want to delete persistent database data.

## Security Considerations

- Store secrets in GitHub Actions Secrets and the server-side `.env` file.
- Do not commit private keys, passwords or access tokens.
- Keep PostgreSQL and Redis private inside the Docker network. With the DR setup, restrict ports 5432 and 6379 to the peer host's IP only.
- Restrict SSH access to trusted IP addresses.
- Use least-privilege access for deployment credentials.
- Use SHA-based image tags to identify deployed versions.
- Keep operating system packages and container images updated.

## Future Improvements

- Add automated backend and frontend tests to the CI pipeline.
- Add image vulnerability scanning.
- Implement deployment rollback using previously deployed image tags.
- Configure HTTPS using a domain name and TLS certificates.
- Add centralized monitoring and alerting.
- Add WAL archiving for PostgreSQL point-in-time recovery (hourly dumps to S3 are already part of the DR setup).
- Consider AWS Systems Manager Session Manager for administrative access.

## Assessment Deliverables

- **GitHub Repository:** https://github.com/Prabhas55/aws-multi-region-disaster-recovery
- **Cloud Platform:** AWS EC2
- **CI/CD:** GitHub Actions
- **Container Registry:** GitHub Container Registry
- **Round 2:** Cross-region disaster recovery (see [Disaster Recovery](#disaster-recovery-round-2))

## Author

**Prabhas Nalajala**

VEGAH DevOps Cloud Engineering Internship Assessment
