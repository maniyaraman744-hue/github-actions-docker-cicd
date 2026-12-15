# 🚀 CI/CD Pipeline Using GitHub Actions & Docker

## 📌 Project Overview

This project demonstrates the implementation of an automated CI/CD pipeline using GitHub Actions and Docker.

The pipeline automatically tests the Python Flask application, builds a Docker image, and pushes the image to Docker Hub whenever new code is pushed to the GitHub repository.

The application can then be deployed locally using Docker.

## 🎯 Project Objectives

- Automate application testing using GitHub Actions.
- Containerize the Python Flask application using Docker.
- Build Docker images automatically.
- Push Docker images to Docker Hub.
- Deploy the application locally using Docker.
- Understand the CI/CD workflow.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application development |
| Flask | Web framework |
| Pytest | Application testing |
| Git | Version control |
| GitHub | Source code management |
| GitHub Actions | CI/CD automation |
| Docker | Application containerization |
| Docker Hub | Docker image repository |
| Docker Compose | Container management |

## 🏗️ Project Architecture

```text
Developer
    |
    v
Python Flask Application
    |
    v
Push Code to GitHub
    |
    v
GitHub Actions Triggered
    |
    v
Install Dependencies
    |
    v
Run Pytest
    |
    v
Build Docker Image
    |
    v
Push Image to Docker Hub
    |
    v
Pull Docker Image
    |
    v
Run Docker Container Locally
    |
    v
Application Successfully Deployed
```

## 📂 Project Structure

```text
github-actions-docker-cicd/
│
├── app.py
├── requirements.txt
├── test_app.py
├── Dockerfile
├── docker-compose.yml
├── README.md
│
└── .github/
    └── workflows/
        └── ci-cd.yml
```

## ⚙️ Application Details

### 1. Flask Application

The application is developed using Python Flask.

It displays a welcome message when accessed through a web browser.

### 2. Dockerfile

The Dockerfile contains instructions to:

- Use Python 3.11 as the base image.
- Set the working directory.
- Install application dependencies.
- Copy application files.
- Expose port 5000.
- Start the Flask application.

### 3. GitHub Actions

GitHub Actions automates the CI/CD process.

The workflow performs the following tasks:

1. Checkout source code.
2. Set up Python.
3. Install dependencies.
4. Run application tests using Pytest.
5. Log in to Docker Hub.
6. Build Docker image.
7. Push Docker image to Docker Hub.

## 🔄 CI/CD Workflow

### Continuous Integration (CI)

Whenever code is pushed to the main branch, GitHub Actions automatically executes the test cases using Pytest.

### Continuous Delivery (CD)

After successful testing, GitHub Actions builds the Docker image and pushes it to Docker Hub.

The image can then be pulled and deployed locally using Docker.

## ▶️ How to Run the Project

### Step 1: Clone Repository

```bash
git clone https://github.com/maniyaraman744-hue/github-actions-docker-cicd.git

cd github-actions-docker-cicd
```

### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 3: Run Application Tests

```bash
pytest -v
```

### Step 4: Build Docker Image

```bash
docker build -t cicd-app .
```

### Step 5: Run Docker Container

```bash
docker run -d -p 5000:5000 --name my-app cicd-app
```

### Step 6: Access Application

Open your browser:

`http://localhost:5000`

Expected output:

```text
Hello! My CI/CD Pipeline is Working!
```

## 🔐 GitHub Secrets Configuration

To authenticate with Docker Hub, configure these repository secrets:

| Secret Name | Description |
|---|---|
| DOCKER_USERNAME | Docker Hub username |
| DOCKER_PASSWORD | Docker Hub access token |

Go to:

GitHub Repository → Settings → Secrets and variables → Actions.

## 🛠️ Troubleshooting & Solutions

During project implementation, the following common issues may occur.

### 1. Git Push Rejected (Fetch First)

**Error:**
```text
! [rejected] main -> main (fetch first)
error: failed to push some refs
```

**Cause:** The remote GitHub repository contains commits that are not available locally.

**Solution:**

```bash
git pull origin main --rebase
git push origin main
```

### 2. Pytest Not Finding Test Cases

**Error:**
```text
collected 0 items
no tests ran
Error: Process completed with exit code 5
```

**Cause:** Pytest could not find any test functions.

**Solution:**

- Ensure the test filename starts with `test_`.
- Ensure test functions start with `test_`.
- Keep the test file in the correct project directory.

Example:

```python
from app import app

def test_home():
    client = app.test_client()
    response = client.get("/")

    assert response.status_code == 200
    assert b"CI/CD Pipeline is Working" in response.data
```

### 3. Pip Command Not Recognized

**Error:**
```text
pip is not recognized as the name of a command
```

**Cause:** Python or pip may not be correctly configured in the system PATH.

**Solution:**

If Python is installed and allowed to run, use:

```powershell
python -m pip install flask pytest
```

### 4. Python Blocked by Application Control Policy

**Error:**
```text
An Application Control policy has blocked this file.
```

**Cause:** Windows Application Control is preventing Python from executing.

**Solution:**

- Check Windows Security notifications.
- Contact the IT administrator if the device is organization-managed.
- Ask the administrator to review the application control policy.
- Do not disable organizational security policies.

### 5. Docker Image Not Found

**Error:**
```text
Unable to find image locally
```

**Cause:** The Docker image is not available on the local system.

**Solution:**

```bash
docker pull YOUR_USERNAME/cicd-app:latest
```

Then run:

```bash
docker run -d -p 5000:5000 YOUR_USERNAME/cicd-app:latest
```

### 6. Docker Container Port Error

**Error:**
```text
port is already allocated
```

**Cause:** Another application or container is already using the requested port.

**Solution:**

Check running containers:

```bash
docker ps
```

Stop the conflicting container if appropriate:

```bash
docker stop CONTAINER_ID
```

Alternatively, use another host port:

```bash
docker run -d -p 5001:5000 YOUR_USERNAME/cicd-app:latest
```

Access the application at `http://localhost:5001`.

### 7. Docker Hub Authentication Failed

**Error:**
```text
unauthorized: authentication required
```

**Cause:** Incorrect Docker Hub credentials or GitHub Actions secrets.

**Solution:**

- Verify Docker Hub username.
- Generate a Docker Hub access token.
- Update `DOCKER_USERNAME` in GitHub repository secrets.
- Update `DOCKER_PASSWORD` with the access token.
- Run the GitHub Actions workflow again.

### 8. GitHub Actions Workflow Failed

**Possible Causes:**

- Incorrect YAML indentation.
- Missing GitHub repository secrets.
- Incorrect Docker image name.
- Missing dependencies.
- Test discovery errors.

**Solution:**

1. Open your GitHub repository.
2. Navigate to the Actions tab.
3. Open the failed workflow.
4. Identify the failed step.
5. Check the error logs.
6. Fix the issue and push the updated code.

## 📈 Project Outcomes

- Implemented an automated CI/CD workflow.
- Integrated GitHub with Docker.
- Automated application testing.
- Built and published Docker images.
- Learned containerized application deployment.
- Practised troubleshooting CI/CD pipeline errors.

## 📚 Lessons Learned

Through this project, I gained practical knowledge of:

- Git and GitHub version control.
- Python Flask application development.
- Automated testing using Pytest.
- Docker image creation and containerization.
- GitHub Actions workflow configuration.
- Docker Hub authentication and image publishing.
- Troubleshooting CI/CD pipeline errors.
- Understanding automated software delivery.

## 🚀 Future Enhancements

- Deploy the application on AWS EC2.
- Integrate Kubernetes using Minikube.
- Add monitoring using Prometheus and Grafana.
- Implement automated deployment.

## 👨‍💻 Author

**Aman Maniyar**

GitHub: [maniyaraman744-hue](https://github.com/maniyaraman744-hue)

Project: GitHub Actions + Docker CI/CD Pipeline
