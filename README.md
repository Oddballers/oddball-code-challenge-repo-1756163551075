# oddball-code-challenge-repo-1756163551075

# Coding Challenge: DevOps Engineer

## Problem Description
Hello, candidate! Welcome to your coding challenge for the position of DevOps Engineer at Oddball. In this challenge, you will be tasked with improving a CI/CD pipeline and automating an application deployment process using Docker, Kubernetes, and Terraform. Your goal is to identify and fix bugs in the starter code provided, enhance the infrastructure as code (IaC) configurations, and ensure a smooth deployment process.

## Requirements
1. Review and debug the provided starter code files.
2. Enhance the CI/CD pipeline configuration to include:
   - Build and deploy stages using GitHub Actions.
   - Integration of a testing phase before deployment.
3. Use Terraform to define a simple infrastructure that includes:
   - An AWS ECS cluster.
   - An S3 bucket for storing application artifacts.
   - An RDS instance for database storage.
4. Document your code changes and deployment process.

## Technical Specifications
- **Languages**: Python, YAML (for GitHub Actions)
- **Tools**: Docker, Kubernetes, Terraform, GitHub Actions
- **Cloud Provider**: AWS
- **Containerization**: You will need to build a Docker image for the application provided in the starter files.
- **Version Control**: Use Git to version your code.

## Evaluation Criteria
- **Functionality**: Does the CI/CD pipeline run without errors? Is the deployment successful?
- **Code Quality**: Is the code clean, well-organized, and adheres to best practices?
- **Documentation**: Are the code changes and deployment processes clearly documented?
- **Problem Solving**: How effectively did you identify and fix the bugs in the provided starter code?
- **Infrastructure Setup**: Did you successfully define and deploy the required AWS resources using Terraform?

## Submission Instructions
1. Clone the starter code repository from the link provided.
2. Make your changes in a separate branch.
3. Once you are done, push your branch to the repository.
4. Create a pull request and provide a summary of your changes in the description.
5. Include a README file that outlines your deployment process and any assumptions made during the challenge.

---

### Starter Code Files

**1. Dockerfile**
```dockerfile
# Dockerfile
FROM python:3.8-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

CMD ["python", "app.py"]
```

**2. app.py**
```python
# app.py
from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return "Welcome to the Oddball App!"

if __name__ == "__main__":
    app.run(host='0.0.0.0', port=5000)
```

**3. terraform/main.tf**
```hcl
# main.tf
provider "aws" {
  region = "us-east-1"
}

resource "aws_ecs_cluster" "example" {
  name = "example-cluster"
}

resource "aws_s3_bucket" "example" {
  bucket = "example-bucket"
  acl    = "private"
}

resource "aws_db_instance" "example" {
  allocated_storage = 20
  engine          = "mysql"
  engine_version  = "5.7"
  instance_class  = "db.t2.micro"
  name            = "exampledb"
  username        = "user"
  password        = "password"
  skip_final_snapshot = true
}
```

**4. .github/workflows/ci-cd.yml**
```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Set up Python
        uses: actions/setup-python@v2
        with:
          python-version: '3.8'

      - name: Install dependencies
        run: |
          pip install -r requirements.txt

      - name: Run tests
        run: |
          python -m unittest discover

  deploy:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to ECS
        run: |
          echo "Deploying to ECS..."
```

Good luck, and happy coding! We look forward to reviewing your submission.