---
#  Technical Installation Manual

---
# Table of contents

1. [Introduction](#introduction)
2. [Prerequisites](#prerequisites)
   - [Core Software Requirements](#core-software-requirements)
   - [Installation Guides](#installation-guides)
3. [Installation](#installation)
   - [Clone the Source Code](#clone-the-source-code)
4. [Deployment and Running](#deployment-and-running)
   - [Webserver Config](#webserver-config)
   - [Method 1: Local Deployment](#method-1-local-deployment)
   - [Method 2: Cloud Deployment using Pre-built Images](#method-2-cloud-deployment-using-pre-built-images)
5. [Development Workflow (Optional)](#development-workflow-optional)
   - [Building Docker Images Manually](#building-docker-images-manually)
   - [Pushing Docker Images to a Registry](#pushing-docker-images-to-a-registry)



## Introduction

This document provides all the necessary information to set up and run the application on a local machine for development and testing purposes.

The system is comprised of three main components: a **React/TypeScript frontend**, a **Go backend API**, and a **PostgreSQL database**. The entire system is containerized using Docker and orchestrated with Docker Compose, which simplifies the setup process and ensures a consistent and reliable environment across different machines.

This manual will explains what you need in terms of software prerequisites, cloning the source code, configuring the environment, and deploying the application using Docker.

## Prerequisites

Before you begin, you must have the following software installed and configured on your system. This setup is based on Docker, making it largely independent of the host operating system (Windows, macOS, or Linux).

### Core Software Requirements

| Software | Required Version | Description |
| :--- | :--- | :--- |
| **Git** | `2.39.2+` | For cloning the source code repository. |
| **Docker Engine** | `25.0+` | For building and running the application containers. |
| **Docker Compose**| `v2.24.5+` | For orchestrating the multi-container application. |

**Note:** The following are only required if you intend to run the services *outside* of Docker for local development. For the standard Docker-based installation, these are not needed on your host machine.

| Software (Optional) | Required Version | Based On                 |
| :------------------ | :--------------- | :----------------------- |
| **Go**              | `1.24+`          | `golang:1.24-alpine`     |
| **Node.js**         | `20.x`           | `node:20`                |
| **npm**             | `10.x`           | Bundled with Node.js v20 |

### Installation Guides

Please use the official documentation linked below to install the required software for your specific operating system.

*   **Git:**
    *   [Installing Git (Official Documentation)](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

*   **Docker Desktop (includes Docker Engine and Docker Compose):**
    *   [**Windows:** Install Docker Desktop on Windows](https://docs.docker.com/desktop/install/windows-install/)
    *   [**macOS:** Install Docker Desktop on Mac](https://docs.docker.com/desktop/install/mac-install/)
    *   [**Linux:** Install Docker Desktop on Linux](https://docs.docker.com/desktop/install/linux-install/) 

## Installation

This section covers cloning the repository and setting up the necessary environment configuration.

### Clone the Source Code

1.  Open your terminal or command prompt.
2.  Navigate to the directory where you want to store the project.
3.  Clone the `main` branch of the repository using the following command:

    ```bash
    git clone https://github.com/COS301-SE-2025/Automated-Scheduling-System.git
    ```

4.  Navigate into the newly created project directory:
    ```bash
    cd Automated-Scheduling-System
    ```

### Configure Environment Variables

The application uses an environment file (`.env`) to manage configuration settings like database credentials and ports.

1.  Create a copy of the example environment file:
    ```bash
    cp .env.example .env
    ```

2.  Open the newly created `.env` file in a text editor. The default content will look like this:
    ```bash
    PORT=8080 # API Port
	APP_ENV=local
	
	# Database config
	BLUEPRINT_DB_HOST=localhost
	BLUEPRINT_DB_PORT=5432
	BLUEPRINT_DB_DATABASE=scheduling_db
	BLUEPRINT_DB_USERNAME=postgres
	BLUEPRINT_DB_PASSWORD=password
	BLUEPRINT_DB_SCHEMA=public
	
	# SMTP details
	MAIL_FROM=
	MAIL_PASSWORD=
    ```

3.  **Important:** Review the settings. You can leave them as default for a standard local installation. However, if port `8080` or `80` are already in use on your system, you will need to change them in both this file and the `docker-compose.yml` file. **It is highly recommended to change `your_secure_password` to a unique, strong password.**

## Deployment and Running

The recommended method for running the system is using Docker Compose, which handles the entire stack.

### Webserver config

We are using Nginx as our webserver and reverse proxy on a server hosted by DISCON, it is also possible change the environment variables
to have the app served directly on port 80/433.

If you are using a reverse proxy like Nginx, make sure to forward the traffic on root(/) to port 5173 and the traffic on (/api) to port 8080.

### Method 1: Local Deployment 

This method builds the Docker images from the source code on your machine and starts all services.

1.  Change API environment variable in the frontend folder. On production the API_BASE_URL should be set to: "/api"
    ```bash
    cd frontend/
    cp .env.example .env
    ```
2.  Ensure you are in the root directory of the project (`Automated-Scheduling-System`).
3.  Run the following command to build and start the containers in the background (detached mode):
    ```bash
    docker-compose up --build -d
    ```
    
    
    **This command will:**
    - `--build`: Build the frontend and backend images based on their respective Dockerfiles.
    - `-d`: Run the containers in detached mode, so they continue running in the background.

    
    ![image](https://github.com/user-attachments/assets/562b432b-3e91-4eb2-9308-8748cea687e8)
    > 💡 You should see similar output

4.  **Verify the Installation:**
    *   Check that all containers are running with the `docker-compose ps` command:
        ```bash
        docker-compose ps
        ```
        You should see the frontend, backend, and database containers with a "running" or "healthy" status.
    *   To access the system:
        *   **Frontend Application:** Open a web browser and navigate to [**http://localhost:5173**](http://localhost:5173).
        *   **Backend API:** The API is accessible at `http://localhost:8080`.

### Method 2: Cloud Deployment using Pre-built Images

This method is intended for deployment on a cloud server or a different machine where you don't have the source code. It pulls pre-built images from Docker Hub.

1.  **Create an Application Directory:**
    ```bash
    mkdir -p ~/scheduling-app && cd ~/scheduling-app
    ```


2.  **Create the `docker-compose.prod.yml` file:**
    ```yml
    cat > docker-compose.cloud.yml << 'EOF'
    services:
      app:
        image: johnakrause/scheduling-backend:latest
        restart: unless-stopped
        ports:
          - "8080:8080"
        environment:
          APP_ENV: production
          PORT: 8080
          BLUEPRINT_DB_HOST: psql_bp
          BLUEPRINT_DB_PORT: 5432
          BLUEPRINT_DB_DATABASE: ${BLUEPRINT_DB_DATABASE}
          BLUEPRINT_DB_USERNAME: ${BLUEPRINT_DB_USERNAME}
          BLUEPRINT_DB_PASSWORD: ${BLUEPRINT_DB_PASSWORD}
          BLUEPRINT_DB_SCHEMA: ${BLUEPRINT_DB_SCHEMA}
        depends_on:
          psql_bp:
            condition: service_healthy
        networks:
          - blueprint

      frontend:
        image: johnakrause/scheduling-frontend:latest
        restart: unless-stopped
        depends_on:
          - app
        ports:
          - "80:5173"
        networks:
          - blueprint

      psql_bp:
        image: postgres:15-alpine
        restart: unless-stopped
        environment:
          POSTGRES_DB: ${BLUEPRINT_DB_DATABASE}
          POSTGRES_USER: ${BLUEPRINT_DB_USERNAME}
          POSTGRES_PASSWORD: ${BLUEPRINT_DB_PASSWORD}
        volumes:
          - postgres_data:/var/lib/postgresql/data
        healthcheck:
          test: ["CMD-SHELL", "pg_isready -U ${BLUEPRINT_DB_USERNAME} -d ${BLUEPRINT_DB_DATABASE}"]
          interval: 10s
          timeout: 5s
          retries: 5
        networks:
          - blueprint

    volumes:
      postgres_data:

    networks:
      blueprint:
    ```


3.  **Create the Production `.env` file:**
    ```bash
    cat > .env 
    APP_ENV=production
    PORT=8080
    BLUEPRINT_DB_DATABASE=scheduling_prod
    BLUEPRINT_DB_USERNAME=postgres
    BLUEPRINT_DB_PASSWORD=your_secure_password
    BLUEPRINT_DB_SCHEMA=public

    ```
    
**Security Warning:** Open the `.env` file and replace `your_secure_password` with a strong, unique password.

4.  **Run the Project:**
    ```bash
    docker-compose -f docker-compose.cloud.yml up -d
    ```
    This command uses the `-f` flag to specify the production-oriented compose file and starts the services in detached mode. The images will be pulled from Docker Hub.

## Development Workflow (Optional)

For developers who wish to contribute, this section details how to build and push your own Docker images to a container registry like Docker Hub.

### Building Docker Images Manually

*   **Build the Frontend Image:**
    ```bash
    docker build -f frontend/Dockerfile.frontend -t your-dockerhub-username/scheduling-frontend:latest ./frontend
    ```
*   **Build the Backend Image:**
    ```bash
    docker build -f internal/Dockerfile.internal -t your-dockerhub-username/scheduling-backend:latest .
    ```

### Pushing Docker Images to a Registry

1.  Log in to your Docker Hub account:
    ```bash
    docker login
    ```
2.  Push the images you built:
    ```bash
    docker push your-dockerhub-username/scheduling-frontend:latest
    docker push your-dockerhub-username/scheduling-backend:latest
    ```
