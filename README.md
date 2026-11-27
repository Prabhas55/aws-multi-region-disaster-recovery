# VEGAH DevOps Job Manager

A containerized job-processing application deployed on AWS EC2 using Docker Compose, GitHub Actions and GitHub Container Registry (GHCR).

The application allows users to submit background jobs through a web interface. Jobs are queued using Redis and BullMQ, processed by a dedicated Node.js worker, and their results are stored in PostgreSQL.

- **Cloud Provider:** AWS EC2
- **Container Registry:** GitHub Container Registry (GHCR)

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
vegah-devops-cloud-assessment/
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── backend/
│   ├── Dockerfile
│   └── src/
│
├── database/
│   └── init.sql
│
├── frontend/
│   ├── Dockerfile
│   └── src/
│
├── nginx/
│   └── default.conf
│
├── worker/
│   ├── Dockerfile
│   └── worker.js
│
├── .gitignore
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
git clone https://github.com/Prabhas55/vegah-devops-cloud-assessment.git

cd vegah-devops-cloud-assessment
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

Do not expose PostgreSQL port 5432 or Redis port 6379 publicly.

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
git clone https://github.com/Prabhas55/vegah-devops-cloud-assessment.git

cd vegah-devops-cloud-assessment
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
- Keep PostgreSQL and Redis private inside the Docker network.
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
- Add automated backups for PostgreSQL.
- Consider AWS Systems Manager Session Manager for administrative access.

## Assessment Deliverables

- **GitHub Repository:** https://github.com/Prabhas55/vegah-devops-cloud-assessment
- **Live Application:** http://app.vegah-dr.indevs.in/
- **Cloud Platform:** AWS EC2
- **CI/CD:** GitHub Actions
- **Container Registry:** GitHub Container Registry

## Author

**Prabhas Nalajala**

VEGAH DevOps Cloud Engineering Internship Assessment

## Disaster Recovery (Round 2)

**Measured (14 Nov 2026):** RTO about 65 s at the public URL; RPO 0 (31 of 31 job records preserved).

Cross-region DR for the whole stack: PostgreSQL streaming replication, Redis replica, Route 53 failover DNS, Terraform-provisioned DR site, and scripted failover/failback.

| Doc | Content |
|---|---|
| [docs/DR.md](docs/DR.md) | Architecture, RTO/RPO, security, limitations |
| [docs/RUNBOOK.md](docs/RUNBOOK.md) | Setup, disaster drill, failover, failback, troubleshooting |
| [docs/SUBMISSION.md](docs/SUBMISSION.md) | Video script and submission email template |
| [terraform/](terraform/) | DR infrastructure as code |
| [scripts/](scripts/) | Failover, failback, verification, RTO measurement |
