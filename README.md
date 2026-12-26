# Movie Picture Pipeline

## Overview

This project implements automated continuous integration and continuous
deployment for a React frontend and Python Flask backend using GitHub
Actions, Docker, Amazon ECR, Amazon EKS, Terraform, and Kustomize.

## Architecture

GitHub -> GitHub Actions -> Docker -> Amazon ECR -> Amazon EKS

The React frontend retrieves movie data from the Flask backend API.
Both applications are exposed through Kubernetes LoadBalancer services.

## CI/CD Workflows

| Workflow | Trigger | Jobs |
|----------|---------|------|
| Frontend CI | Pull request, manual | Lint, Test, Build |
| Backend CI | Pull request, manual | Lint, Test, Build |
| Frontend CD | Push to main, manual | Lint, Test, Build, Deploy |
| Backend CD | Push to main, manual | Lint, Test, Build, Deploy |

Application-specific path filters prevent unnecessary workflow executions.

Linting and unit tests run in parallel. Build jobs depend on successful
lint and test jobs through the needs directive. Deployment jobs depend
on successful builds and image uploads.

Docker images are tagged with the triggering Git commit SHA.

## Infrastructure Setup

The Terraform configuration is located in setup/terraform.

    cd setup/terraform
    terraform init
    terraform validate
    terraform plan
    terraform apply

The configuration creates the VPC, subnets, EKS cluster, managed node
group, ECR repositories, IAM deployment user, and EKS access entry.

Configure Kubernetes access:

    aws eks update-kubeconfig --name cluster --region us-east-1

## GitHub Configuration

Create an environment called AWS-Deployment and restrict deployments
to the main branch.

Configure the following environment secrets:

- AWS_ACCESS_KEY_ID
- AWS_SECRET_ACCESS_KEY

Configure these repository variables:

- AWS_REGION
- EKS_CLUSTER_NAME
- FRONTEND_ECR_URI
- BACKEND_ECR_URI
- REACT_APP_MOVIE_API_URL

AWS credentials must never be committed to source control.

The deployment IAM user has repository-specific ECR permissions,
EKS cluster discovery permissions, and namespace-limited Kubernetes access.

## Deployment Process

1. Provision the infrastructure using Terraform.
2. Configure GitHub environment secrets and repository variables.
3. Run the Backend Continuous Deployment workflow.
4. Retrieve the backend LoadBalancer hostname.
5. Set REACT_APP_MOVIE_API_URL to the backend HTTP URL.
6. Run the Frontend Continuous Deployment workflow.
7. Verify application availability and movie catalog functionality.

Subsequent application changes pushed to main trigger the corresponding
deployment workflows automatically.

## Verification

    kubectl get nodes
    kubectl get deployments
    kubectl get pods
    kubectl get svc

The backend smoke test verifies that the movies endpoint returns
a non-empty JSON array of movies.

The frontend smoke test verifies that the application HTML is served.
Browser verification confirms that movie data is displayed correctly.

## Successful Workflow Evidence

- [Frontend CI - Manual](https://github.com/iim358/movie-picture-pipeline/actions/runs/52003531469)
- [Backend CI - Manual](https://github.com/iim358/movie-picture-pipeline/actions/runs/52003536241)
- [Frontend CD - Manual](https://github.com/iim358/movie-picture-pipeline/actions/runs/52007488722)
- [Backend CD - Manual](https://github.com/iim358/movie-picture-pipeline/actions/runs/52007128160)
- [Frontend CI - Pull Request](https://github.com/iim358/movie-picture-pipeline/actions/runs/52010589081)
- [Backend CI - Pull Request](https://github.com/iim358/movie-picture-pipeline/actions/runs/52008792120)
- [Frontend CD - Push](https://github.com/iim358/movie-picture-pipeline/actions/runs/52010952016)
- [Backend CD - Push](https://github.com/iim358/movie-picture-pipeline/actions/runs/52010092189)

## Troubleshooting

An intermittent HTTP 429 error affected frontend Docker builds when
pulling the Node.js base image from Amazon ECR Public.

The frontend Dockerfile was updated to use the equivalent official
Docker Hub image. Subsequent CI and CD workflows completed successfully.

## Additional Improvements

- Reusable composite actions for dependency installation.
- npm dependency caching.
- Application-specific workflow path filters.
- Namespace-limited deployment permissions.
- Git SHA image tagging.
- Automated rollout verification and post-deployment smoke tests.
- GitHub Actions job summaries.

## Cleanup

Delete Kubernetes LoadBalancer services before destroying infrastructure.

    kubectl delete svc frontend backend

Wait for associated AWS load balancers to be deleted.

Revoke the deployment IAM access key and remove GitHub AWS secrets.

    cd setup/terraform
    terraform destroy

Application screenshots and GitHub Actions run history provide deployment
evidence after the temporary AWS infrastructure is removed.

Before running deployment workflows again, provision the infrastructure
and configure fresh deployment credentials and service URLs.

## License

See LICENSE.md.
