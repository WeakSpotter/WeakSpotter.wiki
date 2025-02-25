# Contributing to WeakSpotter 🚀

Hey there, awesome human! Thanks for thinking about contributing to WeakSpotter! This doc will guide you through the process of making this project even more epic. 🙌

## How to Run the Project Locally 🏠

Ready to get your hands dirty? Let's get this beast running on your machine! You'll need Docker installed. 🐳

1. Clone the repository:
    ```bash
    git clone https://github.com/WeakSpotter/WeakSpotter.git
    cd WeakSpotter
    ```

2. Fire up the application using the `docker-compose.yml` file:
    ```bash
    docker compose up -d && docker compose logs -f
    ```

3. Boom! Access the application at `http://localhost:3000`. 🌐

For development, we use `docker compose watch` to keep things smooth and groovy. This tool auto-rebuilds images and restarts containers whenever you make changes. 🔄

To get started, just run:
```bash
docker compose watch
```

Now you're in development mode, seeing your changes in "real-time". 🛠️

## Branching Strategy 🌲

We keep it simple but effective:

- `main`: The holy grail. Do NOT commit directly here unless you want to break everything. 🚫
- `develop`: The wild west of development. ⚠️
- `litteraly-anything-else`: Your playground. Do your magic here before merging to `develop` or commit directly to `develop` if you're feeling lucky. 🍀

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

## Commit Standards 📝

We follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) standard for commit messages.

Please use it. **Pretty please.** 🙏

## Project Structure 📂

- `backend/`: The brain of the operation, our FastAPI application.
  - `app/main.py`: The entry point for the FastAPI application.
  - `Dockerfile`: Docker config for building the backend image.
  - `requirements.txt`: Python dependencies for the backend.

- `frontend/`: The face of the operation, our React application.
  - `public/index.html`: HTML template for the React application.
  - `src/`: React source files including `App.js` and `index.js`.
  - `Dockerfile`: Docker config for building the frontend image.
  - `package.json`: NPM dependencies and scripts for the frontend.

- `.gitignore`: Files we don't want to track.
- `docker-compose.yml`: Defines and runs multi-container Docker applications.
- `README.md`: The holy documentation.

## Automation & Releases 🤖

We use semantic release to automate versioning and releases. Pre-releases happen on every commit to `develop`, and full releases on every commit to `main`. 🚀

We also use SonarQube to keep our code quality in check. Check out the SonarQube dashboard [here](https://sonarqube.devops-tools.apoorva64.com). 📊

## License 📜

This project is licensed under the GPL-3.0 license. See the [LICENSE](https://github.com/WeakSpotter/WeakSpotter/blob/main/LICENSE) file for more info.
