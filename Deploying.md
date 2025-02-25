# 🚀 WeakSpotter Deployment Guide 🚀

Welcome to the ultimate guide for deploying the WeakSpotter project! Whether you're a local deployment hero or a Kubernetes wizard, we've got you covered. Let's get this show on the road! 🎉

## Table of Contents

1. [Local Deployment with Docker Compose](#local-deployment-with-docker-compose)
2. [Deployment using Docker Compose](#deployment-using-docker-compose)
3. [Kubernetes Deployment with ArgoCD](#kubernetes-deployment-with-argocd)

## Local Deployment with Docker Compose

Ready to get WeakSpotter up and running on your local machine? Follow these steps and you'll be a deployment rockstar in no time! 🤘

1. **Ensure Docker and Docker Compose are installed**: Make sure you have Docker and Docker Compose installed on your machine. If not, what are you waiting for? Go get 'em!

2. **Navigate to the project directory**: Open a terminal and navigate to the root directory of the WeakSpotter project. Time to get down to business!

3. **Build and start the services**: Run the following command to build and start the backend and frontend services defined in the `docker-compose.yml` file:

    ```sh
    docker-compose up --build
    ```

### Explanation of Variables and Volumes

- **Environment Variables**:
  - `SQLITE_PATH`: Path to the SQLite database file used by the backend service.
  - `COMMIT_HASH`: Pass the current commit hash to the backend and frontend services for version tracking. Keep it fresh!
  - `API_URL`: URL of the backend API for the frontend service.
  - `ENV`: Defines the environment in which the frontend service is running (e.g., development, production).

- **Volumes**:
  - `backend_data`: Persist the SQLite database file, ensuring that data is not lost when the backend container is restarted. No data left behind!
  - `/var/run/docker.sock`: Allows the backend service to interact with the Docker daemon. Power up!

### Access the Application

- Backend service: `http://localhost:8000`
- Frontend service: `http://localhost:3000`

Boom! Your local WeakSpotter deployment is live and kicking. 🎉

## Deployment using Docker Compose

Want to take WeakSpotter to the next level and expose it to the world? Follow these steps and become the deployment legend you were born to be! 🌍

### Add a Reverse Proxy

To expose the WeakSpotter application to the internet, use a reverse proxy like Nginx. Here's an example configuration for Nginx:

```nginx
server {
    listen 80;
    server_name weakspotter.example.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /api {
        proxy_pass http://localhost:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Update the Docker Compose File

Update the `docker-compose.yml` file to include the Nginx service and network configuration:

```yaml
version: '3.8'

services:
  backend:
    ...
  frontend:
    ...
  nginx:
    image: nginx:latest
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf
    ports:
      - "80:80"
    depends_on:
      - backend
      - frontend
    networks:
      - weakspotter

networks:
  weakspotter:
```

### Update the Environment Variables

Update the `API_URL` environment variable in the frontend service to point to the Nginx service and set the backend service to production mode:

```yaml
frontend:
  ...
  environment:
    - API_URL=http://weakspotter.example.com/api
    - ENV=production
backend:
  ...
  environment:
    - ENV=production
```

### Deploy the AI-CVE-Explainer Service

Add the AI-CVE-Explainer service to the `docker-compose.yml` file:

```yaml
  ai-cve-explainer:
    image: ghcr.io/weakspotter/ai-cve-explainer
    environment:
      GROK_API_KEY: <api-key>
      API_KEY_NAME: "Authorization"
      API_KEY: <generate-an-api-key>
      POSTGRES_USER: weakspotter
      POSTGRES_PASSWORD: weakspotter
      POSTGRES_DB: weakspotter
      POSTGRES_HOST: ai-cve-explainer-db
      POSTGRES_PORT: 5432
    networks:
      - weakspotter

  ai-cve-explainer-db:
    image: postgres:14
    environment:
      POSTGRES_USER: weakspotter
      POSTGRES_PASSWORD: weakspotter
      POSTGRES_DB: weakspotter
    networks:
      - weakspotter
```

And just like that, you've deployed the WeakSpotter platform using Docker Compose! Remember, it's up to you to configure HTTPS and keep things secure. 🛡️

## Simple Kubernetes Deployment

Ready to deploy WeakSpotter to your Kubernetes cluster with just a few `kubectl` commands? Let's do this! 🚀

First, grab the Kubernetes deployment files from the `WeakSpotter-Kub` directory:

```sh
wget https://raw.githubusercontent.com/WeakSpotter/WS-Deploy/refs/heads/rendered-manifests/argocd/production/production-manifests.yaml
wget https://raw.githubusercontent.com/WeakSpotter/WS-Deploy/refs/heads/rendered-manifests/argocd/common/common-manifests.yaml
```

Now, it's time to make these files your own. Edit them to specify your URL, environment variables, and secrets. Seriously, YOU MUST CHANGE THE SECRETS! 🔒

Once you've customized everything, apply the Kubernetes deployment files to your cluster:

```sh
kubectl apply -f production-manifests.yaml
kubectl apply -f common-manifests.yaml
```

And just like that, you're all set! Your WeakSpotter project is now live on your Kubernetes cluster. Time to celebrate! 🎉

## Kubernetes Deployment with ArgoCD

Ready to conquer the Kubernetes world with ArgoCD? Follow these steps and become the master of your cluster! 🧙‍♂️

1. **Ensure Kubernetes and ArgoCD are installed**: Make sure you have a Kubernetes cluster running and ArgoCD installed and configured. Time to unleash the power!

2. **Apply ArgoCD application configuration**:
    - Navigate to the `WeakSpotter-Kub/argocd` directory.
    - Apply the ArgoCD application configuration to your cluster:

    ```sh
    kubectl apply -f argocd/application.yaml
    ```

3. **Access the ArgoCD UI**: Open the ArgoCD UI in your browser to monitor the deployment process. The URL and access credentials will depend on your ArgoCD setup. Keep an eye on the magic!

4. **Sync the applications**:
    - In the ArgoCD UI, find the `weakspotter-common`, `weakspotter-staging`, and `weakspotter-production` applications.
    - Sync these applications to deploy the backend and frontend services to the respective namespaces (`weakspotter-common`, `weakspotter-staging`, and `weakspotter-production`).

### Adaptation to Specific Deployment Environments

The provided Kubernetes configuration files are examples and should be adapted to fit your specific deployment environment. Adjust namespaces, image repositories, environment variables, and other settings to match your infrastructure and requirements. Make it yours!

### Access the Deployed Application

- Production environment: `https://weakspotter.ozeliurs.com`
- Staging environment: `https://staging.weakspotter.ozeliurs.com`

And there you have it! Your WeakSpotter project is now deployed to your Kubernetes cluster, with automated synchronization and self-healing capabilities provided by ArgoCD. 🎉

## Conclusion

Congratulations! You've made it through the ultimate WeakSpotter deployment guide. Whether you're deploying locally with Docker Compose or in a Kubernetes cluster with ArgoCD, you're now equipped with the knowledge to make it happen. For more detailed configurations, refer to the respective Docker and Kubernetes documentation. Adapt the provided Kubernetes configurations to fit your specific deployment environment. Now go forth and deploy like a pro! 🚀
