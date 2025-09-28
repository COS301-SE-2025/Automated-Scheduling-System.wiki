## Table of contents
- 1. Overall Project & Repository Standards
- 2. Backend (Go) standards
- 3. Frontend standards
- 4. Automated CI/CD
- 5. Overall code and repository structure

### 🏛️ **1. Overall Project & Repository Standards**

*   **Version Control**:
    * **Mono-repo Structure**: The entire project, including the Go backend and React frontend, is managed within a single repository, allowing us to manage a single code base. (The mobile version of the application will also be developed inside this repository.)
    * **Branching Strategy**: A "Feature Branch Workflow" is employed, where features are developed in separate branches and merged into `dev` via pull requests. These pull requests are reviewed by at least one other member of the team and then confirmed by them if it can be rebased/merged into dev. Further indication can be found in the **README.md** and **CI configuration**.

*   **Dependency Management**:
    * **Go**: Standard Go modules are used through out the backend of our system as indicated in the go.mod go.sum files.
    * **Frontend**: **Yarn** is used as the package manager for all node-modules within the system.

*   **Containerization**:
    * The project is set up to be deployed using Docker, and managed via commands seen in our [`Makefile`](https://github.com/COS301-SE-2025/Automated-Scheduling-System/blob/dev/Makefile).

---

### 🖥️ **2. Backend (Go) Standards**

*   **Formatting & Linting**:
    * **`gofmt`**: The standard Go formatter is used to ensure consistent code style throughout the backend portion of our system.
    * **Static Analysis**: A comprehensive suite of static analysis tools is employed, with `golangci-lint` being automatically run in the CI pipeline [`go-test.yml`](https://github.com/COS301-SE-2025/Automated-Scheduling-System/blob/dev/.github/workflows/go-test.yml). 

*   **Code Structure & Naming**:
    * **Project Layout**: The code is organized with a clear separation of concerns. By placing runnable commands in our [`cmd/`](https://github.com/COS301-SE-2025/Automated-Scheduling-System/tree/dev/cmd) file and shared backend logic in our [`internal/`](https://github.com/COS301-SE-2025/Automated-Scheduling-System/tree/dev/internal) folder.
    * **Naming Conventions**: Standard Go conventions are followed, such as :
	    * **CamelCase** for variables and functions. 
		    * ![Pasted image 20250627115600](https://github.com/user-attachments/assets/e726b7e1-db80-4caa-81a2-f236dd181f0c)
	    * **Lowercase and single-word** names for packages. 
		    * ![Pasted image 20250627115619](https://github.com/user-attachments/assets/40ca471e-cf67-49ce-9321-8c80d46dff60)
	    * **PascalCase** for exported struct fields and interface names.
		    * ![Pasted image 20250627115743](https://github.com/user-attachments/assets/4c19fd66-80c3-47c8-b627-3632e39f4f2c)

*   **Testing**:
    * **File Convention**: Test files consistently use the `_test.go` suffix (e.g., `user_test.go`, `engine_test.go`).
	    * ![Pasted image 20250627115918](https://github.com/user-attachments/assets/4a3b420c-c47c-41d0-89d7-48801a9dc339)
	    * ![Pasted image 20250627115930](https://github.com/user-attachments/assets/60ac9d00-4c07-4eab-95b8-6dacfb9fd533)
    * **Test Separation**: The [`Makefile`](c:\Users\marco\OneDrive\Documents\GitHub\Automated-Scheduling-System\Makefile) uses throughout the system defines separate commands for running all tests (` make test`), unit tests (`make utest`), and integration tests (`make itest`).
	    * ![Pasted image 20250627120032](https://github.com/user-attachments/assets/eb9a1738-6c1a-4ca8-b17e-7f498f12915a)
	    * ![Pasted image 20250627120101](https://github.com/user-attachments/assets/5abf9a2c-35eb-482d-855b-2f9b4a4fda16)
	    * ![Pasted image 20250627120124](https://github.com/user-attachments/assets/2b7dffa4-80c8-4aa4-b26a-ac286410e9a2)

---

### 🎨 **3. Frontend (React & TypeScript) Standards**

*   **Linting & Code Quality**:
    * **ESLint**: A strict linting configuration is enforced using ESLint along with the necessary plugins for TypeScript, React Hooks, and React Refresh. This is defined in [`eslint.config.js`](https://github.com/COS301-SE-2025/Automated-Scheduling-System/blob/dev/frontend/eslint.config.js) and run automatically by the CI pipeline.

*   **Code Structure**:
    * **Component-Based Architecture**: The source code is organized into directories for different types of components such as: `pages`, `components`, `layouts`, and `utils`, allowing us to create a more modular and reusable codebase.
    * **Styling**: The Styling and CSS of the frontend application is primarily handled by [Tailwind CSS](https://github.com/COS301-SE-2025/Automated-Scheduling-System/blob/dev/frontend/tailwind.config.js), with global styles and any overrides to the base tailwind classes located in the [`src/styles`](https://github.com/COS301-SE-2025/Automated-Scheduling-System/tree/dev/frontend/src/styles) directory.

*   **Data Validation**:
    * **Schema-based Validation**: [Zod](https://github.com/COS301-SE-2025/Automated-Scheduling-System/blob/dev/frontend/src/utils/validation.ts) is used to define and enforce data validation and error handling for forms such as login and user creation, ensuring data integrity before API calls are made.

*   **Testing**:
    * **Vitest**: The **Vitest** framework is used for unit and integration testing .
    * **Test Structure**: Tests are located in `__tests__` folder and follow a descriptive `describe`/`it` structure. This allows us to explicitly state how each component or function should behave for both positive and negative tests, as well what `it` should return if success or failure is expected.

---

### ⚙️ **4. Automation & CI/CD**

* **Task Automation**: Our `Makefile` provides a standard, common interface for ease of development tasks such as building, testing, seeding, and running the application (both the front and backend portions).
* **Continuous Integration**: GitHub Actions workflows are in place to automatically:
    * Build and test the Go and React applications (`go-test.yml`).
    * Run linters for both backend and frontend code.
    * Create new releases when tags are pushed (`release.yml`).


---

### 📂 5. Overall file/code and repository structure

- **Separation of Concerns :** Each part of our system is broken up into distinct folders.
	- `Internal` = All Go and backend code.
	- `Frontend` = All REACT/Typescipt and frontend related code.
	- `Cmd` = All of the files related to manging our project as well as starting starting our server. Also includes our seeder for our postgres database.

#### Further explanations of each folder :

#### 1. `cmd/`

-   **Purpose:**
    Contains the entry points (main programs) for running and managing the backend system.
-   **Structure:**
    -   `api/`: The main HTTP API server (`main.go`). This is the executable that starts the backend web service.
    -   `drop_all_tables/`, `gen/`, `migrate/`, `seed/`: A collection of utility programs for database management, such as dropping tables, generating code from schemas, running database migrations, and seeding the database with initial data.
-   **Relationship:**
    The `api` program is the primary executable that loads and runs the backend services defined in the `internal/` directory. The other folders contain standalone tools for database setup and maintenance.

#### 2. `internal/`

-   **Purpose:**
    Implements all backend business logic, REST API endpoints, data models, and service integrations. This directory contains the core application code.
-   **Structure:**
    -   `auth/`: Handles authentication and authorization logic, including JWT generation, validation, and user session management. Contains its own handlers, middleware, and service.
    -   `competency/`: Manages employee competencies, which are skills or events that employees are expected to complete.
    -   `database/`: Contains the database connection logic, data models, and any ORM-generated code.
    -   `email/`: Contains logic for sending emails (e.g., for password resets).
    -   `event/`: Manages event scheduling and event definitions (templates).
    -   `matrix/`: Implements the job matrix and related logic. This "matrix" is what links employees to their events. 
    -   `rule_engine/`: The core business rules engine for scheduling validation and handling any rules that the company imposes on their specific sysytem.
    -   `server/`: Handles the main HTTP server setup, including route registration and middleware configuration.
    -   `user/`: Manages user data and profiles.
-   **Relationship:**
    Each feature (`auth`, `event`, `competency`, etc.) is modularized into its own package. The `server/` package wires all these modules together and exposes their functionality through the main API server started from `cmd/api`.

#### 3. `frontend/`

-   **Purpose:**
    Implements the client-side web application using React and TypeScript.
-   **Structure:**
    -   `public/`: Contains static assets like `index.html`, favicons, and images that are copied directly to the build output.
    -   `src/`: The main application source code directory.
        -   `assets/`: Media assets like images and logos that are imported into components.
        -   `components/`: A library of reusable UI components (e.g., `Button`, `Modal`, `DataTable`).
        -   `contexts/`: React Contexts used for managing global state (e.g., `AuthContext`, `ThemeContext`).
        -   `hooks/`: Custom React hooks for reusing stateful logic (e.g., `useFetch`, `useAuth`).
        -   `layouts/`: Page layout components that define the overall structure (e.g., `MainLayout` with a sidebar, `AuthLayout` for login pages).
        -   `pages/`: Top-level components that correspond to application routes (e.g., `CalendarPage`, `DashboardPage`).
        -   `routes/`: Application routing setup and configuration.
        -   `services/`: Modules responsible for all communication with the backend API.
        -   `styles/`: Global CSS and Tailwind CSS configuration.
        -   `types/`: Centralized TypeScript type definitions for data models and API contracts.
        -   `utils/`: General utility functions (e.g., for localStorage, date formatting, validation).
        -   `mocks/`, `__tests__/`: Unit and integration tests for the frontend code.
    -   **Config Files:** Root-level configuration for tools such as : ESLint, Tailwind CSS, Vite, and TypeScript.
-   **Relationship:**
    The frontend is a standalone single-page application (SPA). It communicates with the backend exclusively through the RESTful API calls, defined in the `services/` directory.

#### 4. Project Relationships

-   **Frontend (`frontend/`) to Backend (`internal/`):** Communication occurs strictly over the network via the HTTP REST API, exchanging JSON-formatted data.
-   **Backend (`internal/`) Modularity:** Each feature is self-contained with its own handlers, routers, and services, all registered centrally in the main server package.
-   **Database Management:** Handled by dedicated utility programs in `cmd/` which operate on the model definitions found in `internal/database/`.
-   **Testing:** A comprehensive testing strategy is in place, with dedicated test directories in the frontend (`__tests__/`) and co-located test files in the backend (`*_test.go`), ensuring reliability at all levels.

#### 5. Summary Diagram

```
Automated-Scheduling-System/
│
├── cmd/                # Backend entry points and DB utilities
│   ├── api/            # Main API server
│   ├── migrate/        # DB migration tool
│   └── ...             # Other DB utilities
│
├── internal/           # Backend business logic and API
│   ├── auth/           # Authentication
│   ├── event/          # Event scheduling and Defintions
│   ├── competency/     # Competency management
│   ├── database/       # DB models and connection
│   ├── rule_engine/    # Rules engine
│   ├── server/         # HTTP server setup
│   └── ...             # Other features
│
├── frontend/           # React web client
│   ├── public/         # Static assets
│   ├── src/            # App source code
│   │   ├── components/ # UI components
│   │   ├── pages/      # Top-level pages
│   │   ├── services/   # API service modules
│   │   ├── types/      # TypeScript types
│   │   ├── __tests__/  # Frontend tests
│   │   └── ...         # Other frontend code
│   └── ...             # Configs, styles, etc.
│
├── mobile/           
│   ├── public/         # Static assets
│   ├── app/            # Navigation for mobile app
│   ├── src/            # App source code
│   │   ├── components/ # UI components
│   │   ├── services/   # API request files
│
└── ...                 # Project configs, docs, etc.
```

> In summary, the project is structured with a modular backend (Go), a client side frontend (React/TypeScript) and mobile frontend (REACT Native/TypeScript), and a clear separation of concerns.