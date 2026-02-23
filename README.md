# DevOps Pipeline Accelerator

Self-service CI/CD pipeline generator using GitHub Actions, Jenkins, and ArgoCD with AI-assisted workflow optimization for Java and Python microservices.

[![GitHub Actions](https://img.shields.io/badge/GitHub--Actions-Enabled-2088FF?style=flat&logo=github-actions&logoColor=white)](https://github.com/features/actions)
[![Jenkins](https://img.shields.io/badge/Jenkins-2.4-D24939?style=flat&logo=jenkins&logoColor=white)](https://www.jenkins.io/)
[![ArgoCD](https://img.shields.io/badge/ArgoCD-2.9-EF7B4D?style=flat&logo=argo&logoColor=white)](https://argo-cd.readthedocs.io/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-AWS--EKS-326CE5?style=flat&logo=kubernetes&logoColor=white)](https://kubernetes.io/)

## Overview

DevOps Pipeline Accelerator is a self-service internal developer platform (IDP) that scaffolds production-grade CI/CD pipelines in under 5 minutes. Developers answer a short questionnaire about their project (language, cloud, service type), and the system generates fully configured GitHub Actions workflows, Jenkins Groovy files, and ArgoCD application manifests automatically.

## Key Features

- **Pipeline Scaffolding**: Auto-generates optimized CI/CD pipelines for Java (Maven/Gradle) and Python (Poetry) projects.
- **AI Optimization**: Uses GPT-4 to analyze existing Jenkinsfiles and suggest stage parallelization and caching improvements.
- **GitOps Integration**: Generates ArgoCD Application manifests and Helm chart templates for Kubernetes deployments.
- **Security Scanning**: Integrates OWASP Dependency-Check, Trivy image scanning, and SonarQube quality gates.
- **Self-Service UI**: React portal for pipeline creation, visualization, and run history.

## Tech Stack

- **Backend**: Spring Boot 3.2, Java 17 (pipeline generation API).
- **CI/CD Tools**: GitHub Actions, Jenkins, ArgoCD.
- **Containerization**: Docker, Helm, Kubernetes (AWS EKS).
- **AI Integration**: OpenAI GPT-4 API (pipeline optimization).
- **Frontend**: React.js, ReactFlow (pipeline visualization).

## Project Structure

```text
├── pipeline-generator/    # Spring Boot API for template generation
├── templates/             # GitHub Actions, Jenkins, ArgoCD templates
├── ai-optimizer/          # GPT-4 integration for pipeline analysis
├── developer-portal/      # React self-service UI
└── k8s-infrastructure/    # Helm charts and EKS setup
```

## License

MIT License. See [LICENSE](LICENSE) for details.
