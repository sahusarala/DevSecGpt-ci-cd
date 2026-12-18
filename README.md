# DevSecGpt-ci-cd
# DevSecGPT – AI-Powered Vulnerability Analysis and Automated Remediation Platform

## 1. Project Overview

DevSecGPT is an AI-powered DevSecOps platform designed to identify security vulnerabilities in software projects, analyze security risks, and provide AI-assisted remediation recommendations.

The platform integrates vulnerability scanning, security analysis, automated CI/CD workflows, and AI-based assistance to improve application security throughout the Software Development Life Cycle (SDLC).

It follows the Shift-Left Security approach by identifying vulnerabilities early in the development and deployment process.

## 2. Key Features

- Automated vulnerability analysis.
- AI-powered vulnerability explanation and remediation recommendations.
- Security dashboard for vulnerability monitoring.
- Vulnerability severity and risk analysis.
- Scan history and report management.
- REST API integration using FastAPI.
- React-based frontend dashboard.
- PostgreSQL database integration.
- Docker-based application deployment.
- CI/CD pipeline integration.
- Monitoring using Prometheus and Grafana, where configured.

## 3. Technology Stack

| Component | Technology |
|---|---|
| Frontend | React, Vite, Tailwind CSS |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| Containerization | Docker, Docker Compose |
| CI/CD | Jenkins |
| AI Integration | Ollama, Llama 3.2 |
| Static Code Analysis | SonarQube |
| Container Security | Trivy |
| Dependency Scanning | OWASP Dependency-Check |
| Secret Detection | Gitleaks |
| Monitoring | Prometheus, Grafana |
| Version Control | Git, GitHub |

## 4. System Architecture

DevSecGPT follows a frontend-backend-database architecture with security scanning and AI-assisted analysis integrations.

### Application Workflow

1. Developer accesses the React frontend.
2. Frontend communicates with the FastAPI backend through REST APIs.
3. Backend processes scan requests and security analysis.
4. PostgreSQL stores application data, scan history, and vulnerability information.
5. Configured security scanners analyze source code, dependencies, and container images.
6. AI integration provides vulnerability explanations and remediation recommendations.
7. Results are displayed through the dashboard.

### Architecture Flow

Developer → GitHub → Jenkins CI/CD Pipeline → Security Scanning → Vulnerability Analysis → AI-Assisted Remediation → Dashboard and Reports.

## 5. Project Directory Structure

```text
DevSecGPT/
│
├── backend/
│   └── FastAPI application
│       ├── ai/
│       ├── api/
│       ├── core/
│       ├── database/
│       ├── models/
│       ├── scanners/
│       ├── schemas/
│       ├── services/
│       └── utils/
│
├── frontend/
│   └── React and Vite application
│
├── CICD-Pipeline/
│   └── CI/CD configuration
│
├── monitoring/
│   └── Monitoring configuration
│
├── reports/
│   └── Generated scan reports
│
├── docker-compose.yml
├── .gitignore
└── README.md
```

## 6. Prerequisites

Install the following software before running the application.

| Software | Purpose |
|---|---|
| Windows 10/11 or Linux | Operating system |
| Docker Desktop | Container management |
| WSL 2 | Linux container backend on Windows |
| Git | Version control |
| Web Browser | Accessing the application |

Recommended:
- Minimum 8 GB RAM.
- Stable internet connection.
- Sufficient disk space for Docker images and dependencies.

## 7. Install Docker Desktop

1. Download Docker Desktop from:

   https://www.docker.com/products/docker-desktop/

2. Install Docker Desktop.
3. Enable the WSL 2 backend.
4. Start Docker Desktop.
5. Wait until Docker Engine is running.

Verify installation:

```bash
docker --version
docker compose version
```

## 8. Download the Project

Clone the GitHub repository:

```bash
git clone https://github.com/sahusarala/devsecgpt-ci-cd.git
```

Navigate to the project directory:

```bash
cd devsecgpt-ci-cd
```

Alternatively, download the repository ZIP file from GitHub and extract it.

## 9. Run the Application Using Docker Compose

Docker Compose is used to build and run the configured application services.

### Step 1: Start Docker Desktop

Open Docker Desktop and ensure that Docker Engine is running.

### Step 2: Open Project Directory

Open PowerShell or a terminal inside the project root directory.

Verify that the following file exists:

```text
docker-compose.yml
```

### Step 3: Build and Start Services

Execute:

```bash
docker compose up --build
```

This command builds and starts the services defined in the Docker Compose configuration.

The main application services are:

- PostgreSQL database.
- FastAPI backend.
- React frontend.

Wait until the containers finish starting.

### Step 4: Verify Containers

Open another terminal and execute:

```bash
docker compose ps
```

Check the status of the running services.

### Step 5: Access the Application

Frontend Dashboard:

http://localhost:5173

Backend API:

http://localhost:8000

FastAPI Swagger Documentation:

http://localhost:8000/docs

Backend Health Check:

http://localhost:8000/health

Note: These addresses assume the ports are configured as shown in the Docker Compose file.

## 10. Database Configuration

DevSecGPT uses PostgreSQL as its relational database.

Example development configuration:

| Configuration | Value |
|---|---|
| Database | devsecgpt |
| Username | devsecgpt |
| Password | devsecgpt123 |
| Host (Docker network) | db |
| Port | 5432 |

Database connection string:

```text
postgresql://devsecgpt:devsecgpt123@db:5432/devsecgpt
```

The PostgreSQL database uses a persistent Docker volume to retain data between container restarts.

Security Note: Change default development credentials before production deployment. Never publish real passwords or API keys in a public repository.

## 11. Docker Management Commands

Start services:

```bash
docker compose up
```

Build and start:

```bash
docker compose up --build
```

Run in background:

```bash
docker compose up -d
```

Check containers:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs
```

View backend logs:

```bash
docker compose logs backend
```

View frontend logs:

```bash
docker compose logs frontend
```

View database logs:

```bash
docker compose logs db
```

Stop services:

```bash
docker compose down
```

Stop services and remove database volumes:

```bash
docker compose down -v
```

Warning: Removing volumes can permanently delete stored PostgreSQL data.

## 12. AI Integration – Ollama

DevSecGPT uses Ollama for local AI-powered vulnerability analysis and remediation assistance.

Configured AI model:

```text
llama3.2
```

### Install Ollama

Download Ollama:

https://ollama.com/download

After installation, download the model:

```bash
ollama pull llama3.2
```

Check installed models:

```bash
ollama list
```

Start Ollama if it is not already running:

```bash
ollama serve
```

The backend must be configured with the correct Ollama service URL and port.

When running inside Docker, configure the appropriate host address to access Ollama running on the Windows host.

Note: Ollama is managed separately and is not automatically started by the main Docker Compose configuration.

## 13. Security Scanning and CI/CD Integration

DevSecGPT is designed to integrate security scanning tools into the CI/CD workflow.

### SonarQube

- Static application code analysis.
- Identifies security vulnerabilities.
- Helps improve code quality.

### Trivy

- Container image vulnerability scanning.
- Identifies vulnerabilities in operating system packages and dependencies.
- Supports security checks for container images.

### OWASP Dependency-Check

- Identifies known vulnerabilities in project dependencies.
- Helps detect vulnerable third-party libraries.
- Uses vulnerability information from public databases.

### Gitleaks

- Detects exposed secrets in source code.
- Identifies accidentally committed credentials and tokens.
- Helps prevent sensitive information from entering repositories.

### CI/CD Pipeline Workflow

```text
Developer
    |
    v
GitHub Repository
    |
    v
Jenkins Pipeline
    |
    v
Security Scanning
    |
    +---- SonarQube
    |
    +---- Trivy
    |
    +---- OWASP Dependency-Check
    |
    +---- Gitleaks
    |
    v
Vulnerability Analysis
    |
    v
DevSecGPT Backend
    |
    v
AI-Assisted Remediation
    |
    v
Security Reports
```

Jenkins and the individual security scanners require separate installation and configuration. They are not automatically launched by the main application Docker Compose command.

## 14. Monitoring

DevSecGPT includes a monitoring configuration directory.

Prometheus and Grafana can be used to monitor application metrics and visualize system performance when their services and configurations are deployed.

Backend metrics endpoint:

```text
http://localhost:8000/metrics
```

## 15. API Endpoints

The FastAPI backend provides REST APIs for application operations.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /health | Backend health check |
| GET | /metrics | Application metrics |
| GET | /reports | Retrieve reports |
| GET | /history | Retrieve scan history |
| POST | /scan | Initiate vulnerability scanning |
| POST | /analyze | Analyze security findings |
| POST | /chat | AI assistant interaction |
| POST | /save | Save application data |
| GET | /notifications | Retrieve notifications |
| GET | /reports/pdf | PDF report endpoint |

API documentation:

http://localhost:8000/docs

Note: Actual endpoint availability and request parameters depend on the implemented backend routes.

## 16. Troubleshooting

### Issue 1: Docker Engine is not running

Solution:
- Open Docker Desktop.
- Wait until Docker Engine starts.
- Execute:

```bash
docker info
```

### Issue 2: Port already in use

If ports 5432, 8000, or 5173 are occupied, identify the conflicting process and configure an available port.

### Issue 3: Backend cannot connect to PostgreSQL

Check:
- PostgreSQL container status.
- Database credentials.
- Database hostname.
- Database connection configuration.

### Issue 4: Frontend cannot communicate with backend

Check:
- Backend container status.
- API base URL.
- Frontend environment configuration.
- Browser console errors.

### Issue 5: Containers are not starting

Check container logs:

```bash
docker compose logs
```

Rebuild the application:

```bash
docker compose down
docker compose up --build
```

## 17. Future Enhancements

- Advanced vulnerability prioritization.
- Improved AI-based remediation.
- Additional security scanner integrations.
- Automated security gates in CI/CD.
- Enhanced vulnerability analytics.
- Jira integration for vulnerability tracking.
- Improved monitoring and alerting.

## 18. Project Objective

The primary objective of DevSecGPT is to combine DevSecOps practices, security automation, and artificial intelligence to improve vulnerability detection and remediation.

By integrating security scanning and AI-assisted analysis into the development lifecycle, the platform aims to help developers identify, understand, and address security vulnerabilities earlier.

---

## Author

**Sarala Sahu**

GitHub: https://github.com/sahusarala

**Project Title:** DevSecGPT – AI-Powered Vulnerability Analysis and Automated Remediation Platform for Secure CI/CD Pipelines.
 Automated Remediation Platform for Secure CI/CD Pipelines.
