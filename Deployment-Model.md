# Deployment Model

#### Please open in new tab for ease of viewing

<img width="2000" height="475" alt="Demployment_model" src="https://github.com/user-attachments/assets/b7b810dc-fed7-4475-b11f-ec886dafb37c" />

## 🚀 CI/CD Deployment Workflow Summary

This document summarizes the automated process for testing and deploying the Automated Scheduling System to the in-house Linux server provided by Discon Specialists. The workflow is orchestrated using GitHub Actions and containerized with Docker.

### The process is divided into four main phases:

### 1. Phase 1: Continuous Integration (CI) - The Testing Workflow

This phase is focused on ensuring code quality and stability automatically.

- **Trigger:** The workflow is automatically initiated on a GitHub server whenever a developer creates a **Pull Request** or **merges** code into a branch.
    
- **Automated Steps:**
    
    1. **Environment Setup:** The necessary Go and Node.js environments are configured.
        
    2. **Build:** The frontend and backend applications are compiled.
        
    3. **Testing:** A comprehensive suite of **Unit and Integration tests** is executed to verify functionality.
        
    4. **Code Quality Checks:**
        
        - **Linting:** The code is analysed for stylistic and syntactical errors.
            
        - **Test Coverage:** A report is generated to ensure a sufficient percentage of the code is covered by tests.
            
    5. **Final Checks:** Post-setup checks are performed to ensure the build artifact is valid.
        

### 2. Phase 2: Deployment Trigger

This phase begins the process of moving the validated code to the production server.

- **Trigger:** This workflow is specifically triggered by a **merge into the main branch**.
    
- **Action:** A GitHub Action is used to securely connect to the Discon in-house server via **SSH (Secure Shell)**.
    

### 3. Phase 3: On-Server Build and Containerization

Once a secure connection is established with the Discon server, the application is prepared for deployment on that server.

- **Connection Verified:** The workflow first establishes that the SSH connection is stable.
    
- **On-Server Application Setup:**
    
    - As a final quality gate, the build and test process is **repeated on the target server** to ensure the environment is correctly configured and the code behaves as expected.
        
    - This includes setting up Go and Node.js, building the application, and running all tests and quality checks again.
        
- **Containerization:** Once the build successfully finishes on the server:
    
    1. The **Frontend** application is packaged into a Docker container.
        
    2. The **Backend** application is packaged into a Docker container.
        
    3. The **PostgreSQL Database** is set up within its own Docker container.
        

### 4. Phase 4: Go-Live - Containers Running on Server

This is the final state where the application is live and accessible.

- **Deployment Complete:** All three Docker containers (Frontend, Backend, Database) are up and running on the Discon server.
    
- **Accessing the Application:** Users can now access the live Automated Scheduling System through its designated URL (e.g., schedulingsystem.app).