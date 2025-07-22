
# Airflow devcontainer.json

## What is a Dev Container?

A **Dev Container** (Development Container) is a portable development environment packaged as a Docker container. It lets developers work in a consistent, isolated environment that includes all necessary dependencies, tools, and configurations without polluting their local machine.

Using Dev Containers ensures that everyone on the team has the exact same setup, making it easier to onboard new developers and avoid “works on my machine” problems.

---

## Overview of This Devcontainer

This project uses a Dev Container configured for **Apache Airflow** development. The Dev Container:

- Uses a **Dockerfile** to build a an image with Airflow and Python installed.
- Exposes Airflow’s **API Server** UI on port **8080** for local access.
- Mounts your local `dags` and `plugins` folders into the container for live code editing.
- Sets up Visual Studio Code (VSCode) settings to use Python inside the container.
- Runs as the user `airflow`.

---

## devcontainer.json Configuration Explained

```json
{
  "name": "Airflow Devcontainer",
  "dockerFile": "Dockerfile",
  "context": "..",
  "appPort": [8080],
  "mounts": [
    "source=${localWorkspaceFolder}/dags,target=/opt/airflow/dags,type=bind,consistency=cached",
    "source=${localWorkspaceFolder}/plugins,target=/opt/airflow/plugins,type=bind,consistency=cached"
  ],
  "customizations": {
    "vscode": {
      "settings": {
        "python.pythonPath": "/usr/local/bin/python",
        "python.analysis.extraPaths": [
          "/opt/airflow/dags"
        ]
      }
    }
  },
  "remoteUser": "airflow"
}
````

### Key Elements:

* **name**: Name for the dev container.
* **dockerFile**: The Dockerfile used to build the container image.
* **context**: Build context folder for Docker build.
* **appPort**: Exposes port `8080` from the container to the host for Airflow UI.
* **mounts**: Binds local `dags` and `plugins` folders into the container’s Airflow directories, allowing immediate code changes to reflect inside the container.
* **customizations.vscode.settings**: VSCode configuration inside the container, specifying the Python interpreter path and extra paths for Python analysis (for autocomplete, linting).
* **remoteUser**: Sets the user inside the container to `airflow` for running processes securely.

---


## Benefits

* **Consistency**: Everyone uses the exact same Airflow and Python environment.
* **Isolation**: No local dependencies or environment conflicts.
* **Productivity**: Instant access to logs, UI, and airflow CLI inside the container.
* **Live Development**: Edit DAGs/plugins locally and see immediate effects inside the container.

---

## How to Use

1. Install Docker and VSCode with the Remote - Containers extension.
2. Open the repo folder in VSCode.
3. Choose **Reopen in Container** when prompted.
4. Once inside the container, run Airflow commands or `docker compose up` to start Airflow services.
5. Access the Airflow UI at [http://localhost:8080/](http://localhost:8080).

