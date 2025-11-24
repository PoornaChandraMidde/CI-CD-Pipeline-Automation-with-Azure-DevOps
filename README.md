# CI/CD Pipeline Automation with Azure DevOps
Full CI/CD automation for microservices using Azure DevOps, Jenkins, Docker, and Terraform.

## Architecture Overview
Developer Commit → Azure Repos → Build Pipeline → Docker Build → Terraform Apply → Release Pipeline → Deploy → Monitor

## Project Structure
pipelines/
  ├── build-pipeline.yml
  └── release-pipeline.yml
docker/
  └── Dockerfile
terraform/
  └── main.tf
diagrams/
  └── ci-cd-architecture.png

## Example: Build & Push snippet (Azure Pipelines)
```yaml
trigger:
  branches:
    include: [ main ]

pool:
  vmImage: ubuntu-latest

steps:
  - task: Docker@2
    inputs:
      containerRegistry: acrServiceConnection
      repository: microservice-app
      command: buildAndPush
      Dockerfile: docker/Dockerfile
```
