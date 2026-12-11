
# FileSafe

FileSafe is a secure file storage application built with Flask and MySQL. Uploaded files are encrypted before storage, with separate encryption keys for individual files and user-level access control.

The application is deployed on AWS EC2 using Docker Compose and Terraform, with Jenkins for CI/CD, Nginx for HTTPS and Prometheus and Grafana for monitoring.

**Live Application:** [https://mujthaba.in](https://mujthaba.in)

## Screenshots

| Sign In | Home | Dashboard | Grafana |
|---------|------|-----------|---------|
| ![signin](screenshots/signin.png) | ![home](screenshots/home.png) | ![dashboard](screenshots/dashboard.png) | ![grafana](screenshots/grafana.png) |

## Why FileSafe?

This project brings together secure file storage and practical cloud deployment. It provided hands-on experience with AWS infrastructure, containerization, Infrastructure as Code, CI/CD automation and application monitoring.

## Features

- User registration and authentication.
- RSA-2048 key pair generated for each user.
- AES-256-GCM encryption with a unique key for every uploaded file.
- RSA-OAEP (SHA-256) protection of file encryption keys.
- User-scoped file access and ownership verification.
- Secure file upload, download and deletion.
- Containerized deployment using Docker Compose.
- AWS infrastructure provisioning using Terraform.
- Automated CI/CD using Jenkins.
- Application monitoring using Prometheus and Grafana.

## Technology Stack

| Category | Technologies |
|---|---|
| Cloud | AWS EC2 |
| Infrastructure as Code | Terraform |
| Containerization | Docker, Docker Compose |
| CI/CD | Jenkins, GitHub Webhooks |
| Backend | Python, Flask |
| Database | MySQL |
| Reverse Proxy | Nginx |
| HTTPS | Let's Encrypt, Certbot |
| Monitoring | Prometheus, Grafana |
| Version Control | Git, GitHub |

## Architecture

The application runs as five services managed through Docker Compose.

```text
                    GitHub
                       │
                 Webhook Trigger
                       │
                       ▼
                    Jenkins
                       │
                  SSH Deployment
                       │
                       ▼
                    AWS EC2
                       │
Browser ── HTTPS ──► Nginx ──► Flask ──► MySQL
                       │          │
                       │          ├── Encrypted Files
                       │          └── RSA Private Keys
                       │
                       ▼
                  Prometheus ──► Grafana
```

The Docker Compose stack consists of:

- Flask application
- MySQL database
- Nginx reverse proxy
- Prometheus
- Grafana

Uploaded files, database data and encryption keys are persisted using Docker volumes.

## Deployment and Infrastructure

The application is hosted on AWS EC2, with Terraform used to provision the infrastructure.

Key deployment components:

- **AWS EC2:** Hosts the application and supporting services.
- **Terraform:** Defines the cloud infrastructure.
- **Docker Compose:** Builds, runs and manages the application containers.
- **Nginx:** Routes incoming traffic to the Flask application.
- **Let's Encrypt and Certbot:** Provide and manage HTTPS certificates.
- **Docker Volumes:** Persist application data, uploaded files and encryption keys.

## CI/CD with Jenkins

A GitHub webhook triggers the Jenkins pipeline when code is pushed to the `main` branch.

### Continuous Integration (CI)

Jenkins performs the following checks:

- **Source Checkout:** Retrieves the latest source code from GitHub.
- **Environment Setup:** Creates an isolated Python virtual environment (`.venv`).
- **Dependency Installation:** Installs application requirements and Flake8 inside the virtual environment.
- **Code Linting:** Runs Flake8 to check Python code quality.
- **Application Validation:** Verifies that the Flask application imports successfully.

### Continuous Deployment (CD)

After the CI stages complete successfully, Jenkins connects to the application EC2 instance using SSH credentials managed by Jenkins.

- Pulls the latest source code from the `main` branch.
- Rebuilds the application image.
- Restarts the services using Docker Compose.

```bash
docker compose up -d --build
```

The pipeline automates code validation and deployment. Automated integration and end-to-end tests are not currently implemented.

## Monitoring

Prometheus and Grafana are integrated into the application deployment.

The Flask application exposes metrics through the `/metrics` endpoint using `prometheus-flask-exporter`. Prometheus collects these metrics every 15 seconds, while Grafana provides dashboards displaying:

- Total requests
- Request rates
- Successful and failed requests
- HTTP status distribution

These dashboards provide visibility into application activity and request performance.

## Application Security

FileSafe uses hybrid encryption to protect uploaded files.

1. Each user receives an RSA-2048 key pair.
2. A unique AES-256-GCM key is generated for every uploaded file.
3. The file is encrypted using AES-256-GCM.
4. The AES key is protected using the user's RSA public key with RSA-OAEP and SHA-256.
5. The encrypted file and protected AES key are stored separately from the private key.

Private keys are stored on the server in a separate volume from encrypted files. FileSafe uses server-side encryption and is not a zero-knowledge system.

## Run Locally

**Prerequisites:** Git, Docker and Docker Compose.

Clone the repository:

```bash
git clone https://github.com/MujthabaT/FileSafe.git
cd FileSafe
```

Create a `.env` file and configure the required application, database and Grafana environment variables.

Build and start the services:

```bash
docker compose up -d --build
```

Check the running containers:

```bash
docker compose ps
```

| Service | URL |
|---|---|
| FileSafe | http://localhost |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3001 |

## Project Structure

```text
FileSafe/
├── screenshots/
├── static/
├── templates/
├── terraform/
├── .dockerignore
├── .gitignore
├── Dockerfile
├── Jenkinsfile
├── README.md
├── app.py
├── compose.yml
├── database.sql
├── nginx.conf
├── prometheus.yml
└── requirements.txt
```

## Author

- **GitHub:** [MujthabaT](https://github.com/MujthabaT)
- **LinkedIn:** [mujthabat](https://www.linkedin.com/in/mujthabat)
                        AWS EC2
                           │
Browser ── HTTPS ──► Nginx ─► Flask API ─► MySQL
                           │
                           ├── Encrypted Files (Disk)
                           └── RSA Private Keys (Separate Volume)
                           │
                           ▼
                    Prometheus ─► Grafana
```

Five containers are defined in `docker-compose.yml`:

-   MySQL
-   Flask API
-   Nginx
-   Prometheus
-   Grafana

## Cryptographic Workflow

The following workflow illustrates how FileSafe uses hybrid encryption to protect uploaded files and restore the original file during download.

``` text
User Upload
     │
     ▼
Generate AES-256 Session Key
     │
     ▼
Encrypt File (AES-256-GCM)
     │
     ▼
Encrypt AES Session Key (RSA-OAEP)
     │
     ▼
Store:
• Encrypted File (Disk)
• Wrapped AES Session Key (MySQL)
     │
     ▼
User Download
     │
     ▼
Decrypt AES Session Key (RSA Private Key)
     │
     ▼
Decrypt File (AES-256-GCM)
     │
     ▼
Original File Restored
```

## Encryption

The workflow above provides a high-level overview of the encryption process. The following implementation details explain how FileSafe encrypts, stores, and protects uploaded files.

When a user uploads a file, FileSafe generates a unique **AES-256-GCM** session key to encrypt the file before it is written to disk.

The AES session key is then encrypted using the uploading user's **RSA-2048 public key** with **RSA-OAEP (SHA-256)**. The encrypted AES session key is stored in MySQL, while the encrypted file is stored on disk.

As a result:

- Files are stored only in encrypted form.
- Every uploaded file uses its own unique AES session key.
- Only the owning user's RSA private key can decrypt the corresponding AES session key, ensuring users can access only their own files.

RSA private keys are stored on the server in a separate volume from the encrypted files.

FileSafe implements **server-side hybrid encryption**. Files are transmitted over HTTPS, encrypted on the server using AES-256-GCM, and protected with RSA-2048 key wrapping. Because the server stores the private keys required for decryption, this is **not** a zero-knowledge encryption system.

## Encryption Performance

| File Size (MB) | AES Encrypt (ms) | AES Decrypt (ms) | RSA Wrap (ms) | RSA Unwrap (ms) |
|---------------:|-----------------:|-----------------:|--------------:|----------------:|
| 1 | 4.24 | 0.75 | 0.43 | 1.31 |
| 5 | 5.27 | 4.23 | 0.16 | 1.17 |
| 10 | 8.87 | 8.86 | 0.15 | 0.85 |
| 25 | 21.45 | 21.19 | 0.12 | 0.67 |

AES encryption and decryption time increases approximately linearly with file size because the entire file is processed. RSA key wrapping remains nearly constant because RSA encrypts only the small AES session key rather than the file itself. This demonstrates why hybrid encryption is efficient for large files.

## Routes

| Method | Route | Notes |
|--------|-------|-------|
| GET / POST | `/signup` | Register user and generate RSA key pair |
| GET / POST | `/signin` | Authenticate user |
| GET / POST | `/dashboard` | View owned files and upload new files |
| GET | `/download/<file_id>` | Download and decrypt an owned file |
| POST | `/delete/<file_id>` | Delete an owned file |
| GET | `/logout` | Destroy session |

Authentication is enforced using `@login_required`. Download and delete operations additionally verify file ownership. Requests for another user's file return **404 Not Found** instead of exposing file information.

## CI/CD

Every push to the `main` branch triggers a two-stage GitHub Actions
workflow.

### Continuous Integration (CI)

-   Lints the project using **flake8**
-   Verifies the Flask application imports successfully
-   Builds the Docker image

### Continuous Deployment (CD)

-   Connects to the EC2 instance via SSH
-   Pulls the latest source code
-   Creates the `.env` file from GitHub Secrets
-   Deploys the updated application using:

``` bash
docker compose up -d --build
```

Workflow definition:

``` text
.github/workflows/deploy.yml
```

The CI pipeline validates code quality and build integrity. Automated
integration and end-to-end tests are not currently implemented.

## Infrastructure

Infrastructure is provisioned using Terraform and consists of:

-   AWS EC2 instance
-   AWS Security Group

``` hcl
resource "aws_instance" "filesafe_server" {
  ami           = "ami-006f82a1d5a27da54"
  instance_type = "t3.small"

  root_block_device {
    volume_size = 20
    volume_type = "gp3"
  }
}
```

The security group allows:

-   SSH (22)
-   HTTP (80)
-   HTTPS (443)
-   Prometheus (9090)
-   Grafana (3001)

## Monitoring

The Flask application exposes a `/metrics` endpoint using
`prometheus-flask-exporter`.

Prometheus scrapes metrics every 15 seconds while Grafana visualizes:

-   Total requests
-   Requests per minute
-   Successful requests
-   Failed requests
-   HTTP status distribution

These metrics were used during development and deployment to monitor application health, verify application traffic, and identify request failures.

## Run Locally

```bash
git clone https://github.com/MujthabaT/FileSafe.git
cd FileSafe
nano .env
docker compose up -d
```

| Service | URL |
|---------|-----|
| Application | http://localhost |
| Grafana | http://localhost:3001 |
| Prometheus | http://localhost:9090 |

## Project Structure

``` text
FileSafe/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── screenshots/
├── static/
├── templates/
├── terraform/
├── app.py
├── database.sql
├── docker-compose.yml
├── Dockerfile
├── nginx.conf
├── prometheus.yml
└── requirements.txt
```

## Author

-   **GitHub:** https://github.com/MujthabaT
-   **LinkedIn:** https://www.linkedin.com/in/mujthabat
