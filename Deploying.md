# WeakSpotter Deployment Guide

This guide provides a high-level overview of how to deploy the WeakSpotter project both locally using Docker Compose and in a Kubernetes cluster using ArgoCD.

## Table of Contents

1. [Local Deployment with Docker Compose](#local-deployment-with-docker-compose)
2. [Kubernetes Deployment with ArgoCD](#kubernetes-deployment-with-argocd)

## Local Deployment with Docker Compose

To deploy the WeakSpotter project locally, follow these steps:

1. **Ensure Docker and Docker Compose are installed**: Make sure you have Docker and Docker Compose installed on your machine.

2. **Navigate to the project directory**: Open a terminal and navigate to the root directory of the WeakSpotter project.

3. **Build and start the services**: Run the following command to build and start the backend and frontend services defined in the `docker-compose.yml` file:

    ```sh
    docker-compose up --build
    ```

### Explanation of Variables and Volumes

- **Environment Variables**:
  - `SQLITE_PATH`: Specifies the path to the SQLite database file used by the backend service.
  - `COMMIT_HASH`: Used to pass the current commit hash to the backend and frontend services for version tracking.
  - `API_URL`: Specifies the URL of the backend API for the frontend service.
  - `ENV`: Defines the environment in which the frontend service is running (e.g., development, production).

- **Volumes**:
  - `backend_data`: This volume is used to persist the SQLite database file, ensuring that data is not lost when the backend container is restarted.
  - `/var/run/docker.sock`: This volume allows the backend service to interact with the Docker daemon, which may be necessary for certain operations.

### Access the Application

- The backend service will be available at `http://localhost:8000`.
- The frontend service will be available at `http://localhost:3000`.

This will start both the backend and frontend services, allowing you to interact with the application locally.

## Kubernetes Deployment with ArgoCD

To deploy the WeakSpotter project in a Kubernetes cluster using ArgoCD, follow these steps:

1. **Ensure Kubernetes and ArgoCD are installed**: Make sure you have a Kubernetes cluster running and ArgoCD installed and configured.

2. **Apply ArgoCD application configuration**:
    - Navigate to the `WeakSpotter-Kub/argocd` directory.
    - Apply the ArgoCD application configuration to your cluster:

    ```sh
    kubectl apply -f argocd/application.yaml
    ```

3. **Access the ArgoCD UI**: Open the ArgoCD UI in your browser to monitor the deployment process. The URL and access credentials will depend on your ArgoCD setup.

4. **Sync the applications**:
    - In the ArgoCD UI, find the `weakspotter-common`, `weakspotter-staging`, and `weakspotter-production` applications.
    - Sync these applications to deploy the backend and frontend services to the respective namespaces (`weakspotter-common`, `weakspotter-staging`, and `weakspotter-production`).

### Adaptation to Specific Deployment Environments

The provided Kubernetes configuration files are examples and should be adapted to fit your specific deployment environment. This includes adjusting namespaces, image repositories, environment variables, and other settings to match your infrastructure and requirements.

### Access the Deployed Application

- The production environment will be accessible at `https://weakspotter.ozeliurs.com`.
- The staging environment will be accessible at `https://staging.weakspotter.ozeliurs.com`.

This will deploy the WeakSpotter project to your Kubernetes cluster, with automated synchronization and self-healing capabilities provided by ArgoCD.

## Conclusion

This guide provides a clear and concise overview of deploying the WeakSpotter project locally using Docker Compose and in a Kubernetes cluster using ArgoCD. Follow the steps outlined to ensure a successful deployment. For more detailed configurations, refer to the respective Docker and Kubernetes documentation. Adapt the provided Kubernetes configurations to fit your specific deployment environment.
