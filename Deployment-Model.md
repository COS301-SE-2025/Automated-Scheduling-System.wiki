# Deployment Model

#### Please open in new tab for ease of viewing

<img width="1500" height="550" alt="Deployment_mode_Refinedl" src="https://github.com/user-attachments/assets/3a912204-7632-4cd2-8e5e-61c5257dc330" />

### System Deployment Overview

Our system is hosted on an **In-house Server**, which functions as the primary hardware device. This server runs the **Ubuntu** operating system, providing the foundational layer for our system's software.

### Containerization with Docker

To ensure consistency and isolation between different parts of the application, the system utilizes **Docker** as a containerization platform. This means that the application's various services are packaged into separate containers, each with its own specific dependencies. Three main containers are deployed:

1.  **Frontend Container:** This container is responsible for the user interface.
2.  **Backend Container:** This container handles the core application logic and data processing as well as the API for the frontend and backend.
3.  **Postgres Container:** This container manages the system's data persistence through a relational database.

### Detailed Component Breakdown

#### Frontend

*   **Execution Environment:** The frontend runs within a **REACT 19.1** environment inside its dedicated container.
*   **Communication:** It communicates with the backend services using the **HTTP/Rest** protocol.
*   **Components:** The user-facing application is broken down into several modular components, including:

#### Backend

*   **Execution Environment:** The backend logic is executed in a **GO golang:1.24** environment.
*   **Core Component:** The central piece of the backend is the **Backend API**, which is manifested from the `main.go` artifact. This API serves as the intermediary between the frontend and the database.
*   **Communication:** The Backend Container communicates with the Postgres Container over the **TCP/IP** protocol.

#### Database

*   **Execution Environment:** The database resides in its own container running a **Postgres:latest** image.
*   **Data Storage:** It houses the database schemas that support the application's functionality. These schemas directly correspond to the components.
