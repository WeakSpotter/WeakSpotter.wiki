# Contributing to WeakSpotter

Thank you for considering contributing to WeakSpotter! This document outlines the guidelines for contributing to this project.

## How to Run the Project Locally

To run this project locally, you need to have Docker installed.

1. Clone the repository:
    ```bash
    git clone https://github.com/WeakSpotter/WeakSpotter.git
    cd WeakSpotter
    ```

2. Use the `docker-compose.yml` file to run the application in a containerized environment:
    ```bash
    docker compose up -d && docker compose logs -f
    ```

3. Access the application at `http://localhost:3000`.

For development, this project leverages `docker compose watch` to facilitate development for both the frontend and backend. This tool automatically rebuilds the images and restarts the containers whenever you make changes to the code.

To get started, simply execute the following command:
```bash
docker compose watch
```

This will start the project in development mode, allowing you to see your changes in "real-time".

## Branching Strategy

This repository follows a simple branching strategy:

- `main`: Main branch for the project, do not directly commit to it brother, don't break shiet.
- `develop`: Unstable branch for development.
- `litteraly-anything-else`: Do your shiet here before merging to `develop` or commit directly to `develop` if you're feeling lucky.

```mermaid
gitGraph
   commit id: "Initial Commit" tag: "v1.0.0"
   branch develop
   commit id: "Feature A" tag: "v1.1.0-develop.1"
   branch feature-branch
   commit id: "Feature B"
   checkout develop
   merge feature-branch tag: "v1.1.0-develop.2"
   checkout main
   merge develop tag: "v1.1.0"
```

## Commit Standards

This repository follows the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) standard for commit messages.

Please use it. **Please.**

## Project Structure

- `backend/`: Contains the FastAPI application.
  - `app/main.py`: Entry point for the FastAPI application.
  - `Dockerfile`: Docker configuration for building the backend image.
  - `requirements.txt`: Python dependencies required by the backend.

- `frontend/`: Contains the React application.
  - `public/index.html`: HTML template for the React application.
  - `src/`: React source files including `App.js` and `index.js`.
  - `Dockerfile`: Docker configuration for building the frontend image.
  - `package.json`: NPM dependencies and scripts for the frontend.

- `.gitignore`: Specifies intentionally untracked files to ignore.
- `docker-compose.yml`: Defines and runs multi-container Docker applications.
- `README.md`: Documentation about this project.

## Automation & Releases

We use semantic release to automate the versioning and release process. We do a pre-release on every commit to `develop` and a release on every commit to `main`.

We also use SonarQube to analyze the code quality of the project. You can access the SonarQube dashboard [here](https://sonarqube.devops-tools.apoorva64.com).

## License

This project is licensed under the GPL-3.0 license. See the [LICENSE](https://github.com/WeakSpotter/WeakSpotter/blob/main/LICENSE) file for more information.
