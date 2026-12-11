
# FileSafe

FileSafe is a secure file storage application built with Flask and MySQL. Uploaded files are encrypted before storage, with separate encryption keys for individual files and user-level access control.

The application is deployed on AWS EC2 using Docker Compose and Terraform, with Jenkins for CI/CD, Nginx for HTTPS and Prometheus and Grafana for monitoring.

**Live Application:** [https://mujthaba.in](https://mujthaba.in)


## Screenshots

<table>
  <tr>
    <th>Sign In</th>
    <th>Home</th>
  </tr>
  <tr>
    <td><img src="screenshots/signin.png" width="420" alt="Sign In"></td>
    <td><img src="screenshots/home.png" width="420" alt="Home"></td>
  </tr>
  <tr>
    <th>Dashboard</th>
    <th>Grafana Monitoring</th>
  </tr>
  <tr>
    <td><img src="screenshots/dashboard.png" width="420" alt="Dashboard"></td>
    <td><img src="screenshots/grafana.png" width="420" alt="Grafana Monitoring"></td>
  </tr>
</table>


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
