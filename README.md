# DevSecGpt-ci-cd
# DevSecGPT – AI-Powered Vulnerability Analysis and Automated Remediation Platform

## 1. Project Overview

DevSecGPT is an AI-powered DevSecOps platform designed to identify security vulnerabilities in software projects, analyze security risks, and provide AI-assisted remediation recommendations.

The platform integrates vulnerability scanning, security analysis, automated CI/CD workflows, and AI-based assistance to improve application security throughout the Software Development Life Cycle (SDLC).

It aims to shift security left by identifying vulnerabilities early in the development and deployment process.

## 2. Key Features

- Vulnerability analysis and security scanning.
- AI-powered vulnerability explanation and remediation recommendations.
- Security dashboard for vulnerability monitoring.
- Vulnerability severity and risk analysis.
- Scan history and report management.
- REST API integration using FastAPI.
- React-based frontend dashboard.
- PostgreSQL database for storing application data.
- Docker-based application deployment.
- CI/CD pipeline integration.
- Security monitoring using Prometheus and Grafana (where configured).

## 3. Technology Stack

| Component | Technology |
|---|---|
| Frontend | React, Vite, Tailwind CSS |
| Backend | Python, FastAPI |
| Database | PostgreSQL 16 |
| Containerization | Docker, Docker Compose |
| CI/CD | Jenkins |
| AI Model | Ollama, Llama 3.2 |
| Static Code Analysis | SonarQube, Semgrep |
| Container Scanning | Trivy |
| Dependency Scanning | OWASP Dependency-Check |
| Secret Detection | Gitleaks |
| Monitoring | Prometheus, Grafana |
| Version Control | Git, GitHub |

Note: The availability of each integration depends on its individual configuration. The main Docker Compose deployment starts PostgreSQL, the FastAPI backend, and the React frontend.

## 4. Project Architecture

The application follows a frontend-backend-database architecture.

1. The developer accesses the React frontend.
2. The frontend communicates with the FastAPI backend through REST APIs.
3. The backend processes scan requests and security analysis.
4. PostgreSQL stores application data, scan history, and vulnerability information.
5. Configured security scanners analyze source code and dependencies.
6. The AI integration provides vulnerability explanations and remediation suggestions.
7. Reports and security information are presented through the dashboard.

### Architecture Flow

Developer → React Frontend → FastAPI Backend → PostgreSQL Database

Security Analysis → Configured Scanners → Vulnerability Results → AI-Assisted Remediation → Dashboard and Reports

## 5. Project Directory Structure

```text
DevSecGPT/
│
├── backend/
│   └── FastAPI application and backend modules
│
├── frontend/
│   └── React and Vite application
│
├── CICD-Pipeline/
│   └── CI/CD pipeline configuration
│
├── monitoring/
│   └── Monitoring configuration
│
├── reports/
│   └── Generated scan reports
│
├── docker-compose.yml
├── DOCKER-START-HERE.txt
├── .gitignore
└── README.md
```

## 6. Prerequisites

Before running the project, install the following software:

| Software | Purpose |
|---|---|
| Windows 10/11 or compatible Linux | Operating system |
| Docker Desktop | Container management |
| WSL 2 | Linux container backend on Windows |
| Git | Version control |
| Web browser | Accessing the application |

Recommended development environment:

- 8 GB RAM minimum; more is recommended when running additional security scanners and AI models.
- Stable internet connection for downloading container images.
- Sufficient disk space for Docker images and dependencies.

### Install Docker Desktop

1. Download Docker Desktop:
   https://www.docker.com/products/docker-desktop/

2. Install Docker Desktop.

3. Enable the WSL 2 backend.

4. Start Docker Desktop.

5. Verify the installation:

```bash
docker --version
docker compose version
```

## 7. Download the Project

Clone the repository:

```bash
git clone https://github.com/sahusarala/devsecgpt-ci-cd.git
```

Navigate to the project directory:

```bash
cd devsecgpt-ci-cd
```

Alternatively, download the repository as a ZIP file from GitHub and extract it.

## 8. Run the Project Using Docker Compose (Recommended)

Docker Compose starts the configured application services together.

### Step 1: Start Docker Desktop

Open Docker Desktop and wait until the Docker Engine is running.

### Step 2: Open the Project Folder

Open PowerShell or a terminal inside the project root directory.

Make sure the following file exists:

```text
docker-compose.yml
```

### Step 3: Build and Start the Application

Run:

```bash
docker compose up --build
```

This command:

- Builds the backend Docker image.
- Builds the frontend Docker image.
- Downloads the PostgreSQL image if it is not already available.
- Creates the required Docker network.
- Starts the database, backend, and frontend services.

Wait until the services finish starting.

### Step 4: Verify Running Containers

Open another terminal and execute:

```bash
docker compose ps
```

The configured services are:

| Service | Port |
|---|---|
| PostgreSQL | 5432 |
| FastAPI Backend | 8000 |
| React Frontend | 5173 |

### Step 5: Access the Application

Open your browser:

**Frontend Dashboard:**

http://localhost:5173

**Backend API:**

http://localhost:8000

**FastAPI Swagger API Documentation:**

http://localhost:8000/docs

**Backend Health Check:**

http://localhost:8000/health

## 9. Database Configuration

DevSecGPT uses PostgreSQL as its relational database.

The current Docker Compose configuration uses:

| Configuration | Value |
|---|---|
| Database | devsecgpt |
| Username | devsecgpt |
| Password | devsecgpt123 |
| Host (inside Compose network) | db |
| Port | 5432 |

Database connection string:

```text
postgresql://devsecgpt:devsecgpt123@db:5432/devsecgpt
```

The database service uses the PostgreSQL 16 Alpine image.

A named Docker volume called `postgres_data` is used to persist database data.

**Security note:** These are development credentials from the example configuration. Change the default credentials before deploying the application in a shared or production environment. Do not publish real credentials in GitHub.

## 10. Docker Management Commands

Start the application:

```bash
docker compose up
```

Build and start:

```bash
docker compose up --build
```

Run in the background:

```bash
docker compose up -d
```

Check running containers:

```bash
docker compose ps
```

View application logs:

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

Stop the application:

```bash
docker compose down
```

Stop and remove containers and the named database volume:

```bash
docker compose down -v
```

**Warning:** The last command deletes the PostgreSQL volume and its stored database data.

## 11. API Endpoints

The backend provides REST API endpoints for application operations.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /health | Backend health check |
| GET | /metrics | Metrics endpoint |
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

The actual request parameters and response formats are documented in the FastAPI Swagger interface.

## 12. AI Integration – Ollama

DevSecGPT is designed to use Ollama for local AI-powered vulnerability analysis and remediation assistance.

The configured model is:

```text
llama3.2
```

Install Ollama:

https://ollama.com/download

After installing Ollama, download the model:

```bash
ollama pull llama3.2
```

Check the available models:

```bash
ollama list
```

Start the Ollama service if it is not already running:

```bash
ollama serve
```

The backend must be configured to communicate with the Ollama service. When running in Docker, configure the correct host and port for the Ollama service rather than assuming that localhost inside the backend container refers to the Windows host.

Note: Ollama is not automatically started by the current Docker Compose configuration.

## 13. Security Scanning and CI/CD Integration

The project is designed to integrate security tools into the CI/CD workflow.

### Integrated Security Tools

**Semgrep**
- Static application security testing.
- Identifies insecure coding patterns.

**SonarQube**
- Static code quality and security analysis.
- Identifies code vulnerabilities and quality issues.

**Trivy**
- Container image and dependency vulnerability scanning.

**OWASP Dependency-Check**
- Identifies known vulnerabilities in project dependencies.

**Gitleaks**
- Detects exposed secrets and credentials in source code.

### CI/CD Workflow

The intended CI/CD workflow is:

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
    +---- Semgrep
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

The individual scanners and Jenkins must be installed and configured separately. They are not automatically launched by the main Docker Compose command.

## 14. Monitoring

The project includes a monitoring configuration directory.

Prometheus and Grafana can be used for monitoring application metrics and visualizing system performance when their configurations and services are deployed.

The backend metrics endpoint is:

```text
http://localhost:8000/metrics
```

## 15. Troubleshooting

### Issue 1: Docker Engine is not running

Solution:
- Open Docker Desktop.
- Wait until the engine starts.
- Verify using:

```bash
docker info
```

### Issue 2: Port already in use

If ports 5432, 8000, or 5173 are occupied, identify the conflicting process and configure an available port.

### Issue 3: Backend cannot connect to PostgreSQL

Check:
- PostgreSQL container status.
- Database credentials.
- Database hostname inside the Docker network.
- Backend database connection configuration.

### Issue 4: Frontend cannot communicate with backend

Check:
- Backend container status.
- API base URL.
- Frontend environment configuration.
- Browser console and backend logs.

### Issue 5: Containers are not starting

View logs:

```bash
docker compose logs
```

Rebuild the containers:

```bash
docker compose down
docker compose up --build
```

## 16. Future Enhancements

- Advanced vulnerability prioritization.
- Improved AI-based remediation.
- Additional security scanner integrations.
- Automated security gates in CI/CD pipelines.
- Enhanced vulnerability analytics.
- Jira integration for vulnerability tracking.
- Improved monitoring and alerting.

## 17. Project Objective

The primary objective of DevSecGPT is to combine DevSecOps practices, security automation, and artificial intelligence to make vulnerability detection and remediation more efficient.

By integrating security scanning and AI-assisted analysis into the development lifecycle, the platform aims to help developers identify, understand, and address security vulnerabilities earlier.

---

## Author

**Sarala Sahu**

GitHub: https://github.com/sahusarala

**Project:** DevSecGPT – AI-Powered Vulnerability Analysis and Automated Remediation Platform for Secure CI/CD Pipelines.
