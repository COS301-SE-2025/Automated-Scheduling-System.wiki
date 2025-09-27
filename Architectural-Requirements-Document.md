
***

# 🏛️ Architectural Requirements Document

This document outlines the architectural design, strategies, and technological choices for the **Automated Scheduling System**.

---

## Table of contents
- [1. Architectural Design Strategy](#1-architectural-design-strategy)
- [2. Architectural Strategies](#2-architectural-strategies)
- [3. Architectural Quality Requirements](#3-architectural-quality-requirements)
- [4. Architectural Design and Patterns](#4-architectural-design-and-patterns)
  - [4.1 Architectural Diagram](#41-architectural-diagram)
  - [4.2 Architectural Patterns](#42-architectural-patterns)
  - [4.3 Design Patterns](#43-design-patterns)
- [5. Architectural Constraints](#5-architectural-constraints)
- [6. Technology Stack Justification](#6-technology-stack-justification)
- [7. Overall Technology Stack ](#7-overall-technology-stack)

---

## 1. Architectural Design Strategy

In close collaboration with the client, the team established the system's **quality requirements**, which then guided all **design and architectural decisions**. Other strategies, such as decomposition and generating test cases, are continuously used throughout the development process to enable parallel development and meet functional needs. The core of the architectural design phase is centred on meeting the identified quality standards.

### Reasons for this choice:
1.  **Client-Centric Prioritization**: We prioritized architectural aspects when making our design and architectural decisions. This approach focused on client satisfaction by directly aligning the system's design with their quality and core requirements, including performance, modularity, and scalability. This also allowed us to effectively prioritize requirements.

2.  **Cost and Time Efficiency**: By clearly defining quality requirements upfront, we **avoided expensive reworks.** This focus streamlined development efforts, optimizing resource use and accelerating delivery.

3.  **Informed Architectural Choices**: These quality requirements directly led to **informed architectural choices**. They guided our technical decisions, such as selecting appropriate frameworks and libraries, and allowed us to implement **architectural patterns** that addressed the core system requirements from the initial design phase.

---

## 2. Architectural Strategies

- **Chosen Architectures**:
    - **Backend (Go API)**: A **Modular Monolith** architecture.
    - **Frontend (React) & Mobile (React Native)**: A **Client-Server** architecture using the **Model-View-ViewModel (MVVM)** pattern.

- **Explanation of Client-Server Architecture**:
    - **Clients**: React Web App, React Native Mobile App.
    - **Server**: Go API.
    - **Communication**: REST APIs.

- **Explanation of the MVVM architectural pattern**
	- **View**: UI components, forms, layouts, and the presentational parts of pages that render the entire UI.  
	- **ViewModel**: Contexts such as the AuthContext , ThemeContext and custom hooks (useAuth, useTheme, useFetch) hold state, side-effects, and UI-facing logic; pages often act as “containers” that bind view-model data to views.  
	- **Model**: services (api.ts, auth.ts, eventService.ts, userService.ts, competencyService.ts, etc.) plus types (src/types) encapsulate data access and domain DTOs.

- **Explanation of Modular Monolith Architecture**:
    - **Presentation/API Layer**: Receives HTTP requests, validates input, and calls the appropriate service.
    - **Service/Application Layer**: Arranges business operations, uses domain entities, and interacts directly with the data access layer. It will also include core scheduling logic, rule evaluation, and integration with external services.
    - **Domain Layer**: Defines the core business objects (e.g., `Employee`, `Schedule`, `Rule`, `Event`) and their associated logic. The Domain-Specific Language (DSL)/rule engine will specifically interact with these objects.
    - **Data Access Layer**: Handles all communication with the database and external APIs.
    > This structure allows the Go portion of our program to be deployed logically as a single unit but developed physically as interconnected layers.

- **Database (PostgreSQL)**:
    - Chosen for its standard relational database design. This allows us to use proper indexing for enhanced query performance and enforce relational integrity.

---

## 3. Architectural Quality Requirements

The following quality attributes (non-functional requirements) are prioritized to guide our design.

1.  **🔒 [Security]**
    > **Definition:** The system must protect company/employee data from unauthorized access and withstand common web-based attacks.
    >
    > **Test:** Implement **role-based access control (RBAC)** for all API endpoints. All passwords stored in the database must be encrypted using a modern, suitable encryption standard.

| Stimulus Source  | Client/Companies                                                                                                                                                                                                                                                      |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Stimulus         | The system needs to able handle secure access to the required company data, such that different companies cannot view or modify each other information.                                                                                                               |
| Response         | Ensure that all passwords are encrypted within the system using a modern hashing algorithm (we are using bcrypt.) Ensure that there is a reliable and working permissions system that only allows company specific employees to view/modify their own companies data. |
| Response Measure | Users should only be able to view their own companies data and employee information. All passwords stored within the database should not be visible in plain text.                                                                                                    |
| Environment      | During company registration and general lifecycle of the system. At no point in time should the security of the system be breached.                                                                                                                                   |
| Artifact         | The authentication and registering components of the system such as the database and user management.                                                                                                                                                                 |

2.  **✅ [Availability]**
    > **Definition:** The system must be operational and accessible to users with minimal downtime, especially since rules are heavily involved with dates and times and need constant validation.
    >
    > **Test:** The core services must maintain **99.5% uptime**, excluding scheduled maintenance windows.

| Stimulus Source  | Client/Capstone Team                                                                                                                                                                                                 |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Stimulus         | The system relies heavily on events and rules revolving around dates, therefore the system needs to be operating as much as possible due to the need of time based rules constantly being checked within the system. |
| Response         | Ensure that the system is thoroughly tested under high loads to ensure that is stable and under these conditions and does not go down unexpectedly.                                                                  |
| Response Measure | Look at the mean time to failure and average up time of the system, ensuring it is down only during scheduled maintenance such that the companies can be notified.                                                   |
| Environment      | During the entire systems lifecycle and especially under peak load, when a large number of requests are being made to the server.                                                                                    |
| Artifact         | The entire system, especially the rule engine and server are involved in this process.                                                                                                                               |

3.  **🚀 [Performance]**
    > **Definition:** The system must respond to user requests in a timely manner under expected loads. The backend must handle concurrent requests efficiently from different companies.
    >
    > **Test:** The API response time for 95% of read requests must be under **250ms**.

| Stimulus Source  | Client/Capstone Team/Comapnies                                                                                                                                                                                                                     |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Stimulus         | The API/server needs to respond to requests in a timely manner, not slowing down when the system is under heavier loads.                                                                                                                           |
| Response         | Optimise database queries and response returns. Ensure the architecture we have chosen is able to handle concurrent requests. Use loading screens and notifications to let users know that their actions are performing actions within the system. |
| Response Measure | The time taken for a successful responses should be under 250ms. The time it takes for a user to login or register their company should be relatively fast depending on the current load.                                                          |
| Environment      | During peak usage or when multiple companies are all using the system at once.                                                                                                                                                                     |
| Artifact         | The server/API along with the structure of the backend.                                                                                                                                                                                            |

4.  **📈 [Scalability]**
    > **Definition:** The system must handle an increasing number of users and requests without significant performance degradation, such as when a new company registers.
    >
    > **Test:** The system must handle **100 concurrent requests per second** while maintaining the defined performance metrics.


| Stimulus Source  | Capstone team                                                                                                                                                   |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Stimulus         | The system needs to able maintain reliable performance and speed as the number of companies using it expands.                                                   |
| Response         | Ensure that the server we are using for deployment is able to handle multiple concurrent requests                                                               |
| Response Measure | The system is able to successfully handle multiple companies at once without the overall speed of the system degrading and response times remaining consistent. |
| Environment      | The architectural design of the system as well as the speed and nature of the server it is deployed on.                                                         |
| Artifact         | The system itself: handling logins, event scheduling, rule creations, new company registrations, etc..                                                          |


5.  **🔧 [Maintainability]**
    > **Definition:** The system should be easy to modify, fix, and update. It must be generic enough for any company to use for their scheduling and event registration needs.
    >
    > **Test:** Achieve a **Cyclomatic Complexity score of less than 10** for 90% of methods/functions. Code coverage from automated tests must be **above 80%**.

| Stimulus Source  | Client                                                                                                                                                                                              |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Stimulus         | The code used to build the system needs to adhere to modern standards, be modular and be documented well enough such that the clients developer team can continue working the system after release. |
| Response         | Ensure that all code is built with modularity in mind and that components can be reused. Use modern coding standards such that developers are able to read and understand it effectively.           |
| Response Measure | Use linters, unit test, integration test, end to end tests and continuous testing throughout the project to ensure all code is working as expected and is in a readable and secure format.          |
| Environment      | The actual code used within the system whether it is backend, frontend or integration (staging tables.)                                                                                             |
| Artifact         | The entire logic and documentation of the code used within the system.                                                                                                                              |


6.  **👤 [Usability]**
    > **Definition:** The system's interface must be intuitive, efficient, and easy to learn for HR users. Key operations, such as creating a schedule or defining a new rule, should be achievable with minimal training and without confusion.
    >
    > **Test:** A new HR user, with no prior training, can successfully create a new employee schedule with at least two custom rules in **under 5 minutes**. The new HR user should also be able to navigate the system intuitively.

| Stimulus Source  | HR User / Client                                                                                                                                                                                                                                                                                                                               |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Stimulus         | An HR user attempts to perform a core scheduling task for the first time, such as creating a new weekly schedule for a team or defining a business-specific rule.                                                                                                                                                                              |
| Response         | The system provides a clear, guided workflow with intuitive UI elements. Complex actions such as rule creation are simplified through a graphical interface, minimizing the need for the user to consult external documentation. The user is able to consult the help page for FAQs and the user manual for guidance on how to use the system. |
| Response Measure | A new user can successfully create a valid schedule in under 5 minutes with a minimal number of errors or backtracking steps. The user is able to navigate to all the necessary pages when trying to create a new business rule and understand how the page works through the help menu if necessary.                                          |
| Environment      | During normal operation, when a user is interacting with the system's frontend to manage schedules, employees, and rules.                                                                                                                                                                                                                      |
| Artifact         | The Web Application (React) and mobile application (React Native) UI components, specifically the calendar, rule creation, competency  and employee management pages.                                                                                                                                                                          |

---

## 4. Architectural Design and Patterns

### 4.1 Architectural Diagram

<img width="978" height="1011" alt="Architecture_diagram_updated" src="https://github.com/user-attachments/assets/d0cd7f43-4a88-4e92-a890-4636b6c3a773" />

### 4.2 Architectural Patterns

#### System Overview
The Automated Scheduling System consists of 4 main systems:
-   **UI**:
    -   Web Application (React)
    -   Mobile Application (React Native)
-   **Backend API**:
    -   Connects the frontend to the Go backend for serving requests and responses.
-   **Database**:
    -   Our internal ORDBMS used to manage employee data, create rules, schedules, and automate processes.
-   **Discon Database**:
    -   An external database containing company information for our system. Such as their employee information, competencies and already existing events.

The overall system employs a **Client-Server** architecture. The frontend clients (React and React Native) are structured internally using the **Model-View-ViewModel (MVVM)** pattern. The backend is built as a **Modular Monolith**, with its internal logic organized using a **Layered (or N-Tier) Architecture**. Each backend feature (auth, event, competency, etc.) is a self-contained module that follows this layered structure.

#### Justification for the Client-Server Architecture
Separating the frontend and backend into a client-server model allows us to build a modern, flexible application for the following reasons:

-   **1. Separation of Concerns and Team Specialization**: This is the primary benefit for our development process. It allows developers to focus on different areas simultaneously—some working on backend features while others build new frontend features—increasing overall development speed.

-   **2. Multi-Platform Support and Code Reusability**: By creating a single, centralized Go API server, we provide a unified backend for both our web and mobile apps. This ensures data and business logic are consistent across all platforms and drastically reduces development and maintenance overhead.

-   **3. Independent Scalability**: The client and server have different scaling needs. This allows us to scale the Go API server by deploying more instances behind a load balancer to handle high traffic, without touching the client-side applications.

-   **4. Enhanced Security**: All sensitive information (database credentials, secret keys, complex business rules) resides securely on the server. The client can only interact with data through the well-defined and controlled REST API, which handles authentication and authorization for every request.



#### Justification for the Modular Monolith Architecture
A Modular Monolith for the Go backend prioritizes simplicity and structure, especially in the early-to-mid stages of our project.

-   **1. Avoids Premature Complexity of Microservices**: Microservices introduce significant operational overhead (complex CI/CD, distributed logging, network latency). The monolith is vastly simpler to develop, test, and deploy as a single unit, allowing us to deliver features faster.

-   **2. High Cohesion, Low Coupling**: Structuring our code into distinct logical layers (**Presentation, Service, Domain, Data Access**) creates a clear separation of purposes.
    -   **High Cohesion**: Code related to a specific business capability (e.g., "Scheduling") is located in the same module, making the system easier to understand.
    -   **Low Coupling**: Modules interact through well-defined interfaces, meaning a change inside one module is less likely to affect others, enhancing maintainability.

-   **3. Simplified Development and Debugging**: A developer can trace a request from the API endpoint through all layers within a single application and IDE. Database transactions are also straightforward, as an operation using multiple domain objects can be wrapped into a single, ACID-compliant transaction.

#### Justification for the Model-View-ViewModel (MVVM) Architecture
For our frontend applications (React and React Native), we have adopted the MVVM architectural pattern. This choice provides a robust structure for managing UI complexity and state, directly supporting our key quality requirements:

- **1. Enhanced Maintainability and Testability**: This is the main benefit. MVVM enforces a strict separation between the UI (View) and the presentation logic/state (ViewModel). This decoupling makes the codebase significantly easier to understand, debug, and safely modify. Crucially, it allows the ViewModel—which contains the bulk of the client-side logic—to be unit-tested in isolation without needing to render any UI. This is essential for achieving our Maintainability requirement.
    
- **2. Facilitates Parallel Development**: The clear boundaries between the View and ViewModel allow team members to work on different parts of a feature simultaneously with minimal conflict. A developer focused on UI/UX can build the View components while another implements the state management and user interaction logic in the ViewModel, accelerating our development process.
    
- **3. Supports Higher Usability** : By abstracting complex state management and data-fetching logic into the ViewModel, our UI developers are free to concentrate exclusively on building a clean, responsive, and intuitive user experience in the View. This focus helps ensure the final product is easy to navigate for HR users, directly supporting our usability goals.

#### Justification for the Layered (N-Tier) Architecture
Applying a Layered Architecture within each module of our Go backend provides a structured and maintainable way to organize the internal logic. This pattern allows us to achieve our quality requirements, especially maintainability and testability.

- **1. Clear Separation of Concerns and High Cohesion**: This is the primary benefit. By dividing the logic into distinct layers—**Presentation (API Handlers)**, **Service (Business Logic)**, **Domain (Core Entities)**, and **Data Access (Repository)**—we ensure each part of the application has a single, well-defined responsibility. This makes the codebase significantly easier to understand, navigate, and debug for all team members. 
    
- **2. Enhanced and Independent Testing**: The layered structure allows us to test each part of the system in isolation. For example, we can write unit tests for the **Service Layer** by mocking the **Data Access Layer**. This means we can verify complex business logic without needing a live database connection, making our tests faster and more reliable. This ensures that a change in one layer (like a database query optimization) does not affect the tests in another module.
    
- **3. Controlled Dependencies and Flexibility**: The architecture enforces a strict, one-way flow of dependencies: the Presentation layer depends on the Service layer, which depends on the Domain and Data Access layers. A layer can never call "upwards." This promotes low coupling. For instance, the business logic in the Service layer is completely unaware of HTTP. This abstraction makes it easier to change or replace underlying technologies (e.g., swapping database drivers) without impacting business logic.
    
- **4. Facilitates Parallel Development**: Once the interfaces between the layers are defined, team members can work on different layers simultaneously with minimal conflict. For example, one developer can build the API endpoints and request validation in the **Presentation Layer** while another implements the corresponding business logic in the **Service Layer**. This division of labour is highly effective accelerating development and aligning perfectly with our strategy of enabling parallel workstreams.

### 4.3 Design Patterns
-   **React (Frontend)**:
    1.  **State Reducer**: For user authentication.
    2.  **Component-Based Architecture**: All UI is broken into reusable components (e.g., `Sidebar`, `UserTable`).
    3. **Provider Pattern :** This pattern provides a way to pass data through the component tree without having to pass props down manually at every level. It's used for managing global or shared states.
    4. **Layout Component Pattern :** This pattern uses wrapper components such as, `MainLayout.tsx` and `AuthLayout.tsx` ,  to define a consistent page structure (e.g., with a header, sidebar, and content area) that can be applied to multiple pages.
-   **Go (Backend)**:
    1. **Layered Architecture :** Each feature (`auth`, `event`, `competency`, etc.) is a self-contained package that follows a consistent internal structure.
    2. **Chain of Responsibility :** Used in our authentication middleware.
    3. **Singleton :** For the `dbInstance` used to make database queries.
    4. **Decorator Pattern :** Middleware functions intercept requests to perform initial concerns such as authentication, logging in, or request validation before the request reaches the main handler for that specific function.
    5. **Repository Pattern :** This layer abstracts the underlying data source (the database). It centralizes data access logic, making it easier to manage and test.

---

## 5. Architectural Constraints

### Client Constraints
- **Hosting Environment**: The final application is to be hosted on Discon's in-house server. The server is currently being tested now for demo 3, however we are not sure
- **Flexibility Requirement**: The application needs to be generic enough for any company to use for their specific business needs. This has been a challenge in terms of how we structure our database and how our rule engine will interact with the entire system for each company individually.

### Security Constraints
- **Data Sensitivity**: The application works with real company and employee data, requiring modern security standards to prevent information leaks or attacks.

### General Constraints
1.  **Time Constraints**: We must meet functional requirements for each demo while balancing other university coursework.
2.  **Resource Availability**: We lack access to various HR companies' APIs and need to coordinate with our client to integrate them into our system through staging tables.
3.  **Team Collaboration**: Working in a group of 5 requires effective communication and task delegation.
4.  **Budget Constraints**: We rely solely on what our client can provide. For example, hosting is dependent on their in-house server.
	- The SMS platform we plan to use is also provided to use via the client, which we are currently testing. 

---

## 6. Technology Stack Justification

Each selection was made after evaluating multiple options to best align with our proposed **Modular Monolith** and **Client-Server** architecture.

### 1. Backend Language & Framework
The backend is the core of our system, designed as a Modular Monolith to perform well under high loads and handle concurrent scheduling and rule evaluations.

#### Option 1: Node.js (with Express.js / NestJS)
> **Overview**: Node.js uses an event-driven, non-blocking I/O model, making it lightweight and efficient for I/O-heavy applications.
- **Pros**:
    - ✅ **Full-Stack JavaScript**: Allows for a single language across the entire application.
    - ✅ **Large Ecosystem**: NPM is the largest software registry in the world.
    - ✅ **Fast I/O**: Excellent for real-time applications and APIs with many concurrent connections.
- **Cons**:
    - ❌ **Single-Threaded**: Not ideal for CPU-intensive tasks, which can block the event loop.
    - ❌ **Asynchronous Complexity**: Can lead to "callback hell," though mitigated by modern syntax.
    - ❌ **Type Safety**: Requires TypeScript to achieve compile-time safety.

#### Option 2: Python (with Django / FastAPI)
> **Overview**: Python is known for its readability and rapid development. Django is a full-featured framework, while FastAPI is a modern, high-performance API framework.
- **Pros**:
    - ✅ **Rapid Development**: Simple syntax and comprehensive frameworks allow for building quickly.
    - ✅ **Mature Ecosystem**: Strong libraries for data science, machine learning, and more.
    - ✅ **Great Documentation**: Both the language and its frameworks are well-documented.
- **Cons**:
    - ❌ **Performance**: Slower than compiled languages for raw computation due to being interpreted and using the GIL.
    - ❌ **Concurrency Model**: Not as mature or performant as Go's model.

#### Option 3: Go (Golang)
> **Overview**: A statically typed, compiled language designed by Google for simplicity, reliability, and efficiency, with a strong focus on concurrency.
- **Pros**:
    - ✅ **Excellent Performance**: Compiles to a single machine code binary with performance close to C/C++.
    - ✅ **Built-in Concurrency**: Goroutines and channels provide a simple, powerful model for concurrent operations.
    - ✅ **Static Typing**: Enforces type safety at compile time, reducing runtime errors.
    - ✅ **Simplicity**: Small, simple syntax makes it easy to learn and read.
    - ✅ **Single Binary Deployment**: Simplifies the deployment process.
- **Cons**:
    - ❌ **Less Opinionated Frameworks**: Go frameworks tend to be minimalist, potentially requiring more boilerplate.
    - ❌ **Error Handling Verbosity**: Explicit `error` return values can lead to more verbose code.

### 🏆 **Final Choice: Go**

 **Justification**:
 - **Aligns with Modular Monolith**: Go's package system naturally encourages the separation of concerns needed for our layered architecture.
 - **Performance and Concurrency**: The application's core logic involves scheduling and rule evaluation. Go's lightweight goroutines are perfectly suited to run these operations concurrently, ensuring the API remains responsive.
 - **Maintainability at Scale**: As the monolith grows, Go's static typing will be crucial for maintaining code quality and ensuring contracts between internal layers are respected.

---

### 2. Frontend Web Framework
The web client needs to be a modern, responsive, and intuitive interface that communicates with our Go backend via REST APIs.

#### Option 1: Angular
> **Overview**: A full-fledged, "batteries-included" framework by Google that uses TypeScript and provides an opinionated approach to building applications.
- **Pros**:
    - ✅ **Comprehensive**: Includes everything needed out of the box (routing, state management, etc.).
    - ✅ **Opinionated Structure**: Enforces consistency, which is beneficial for large teams.
- **Cons**:
    - ❌ **Steep Learning Curve**: Can be complex for new developers.
    - ❌ **Verbosity**: Often requires more boilerplate code.

#### Option 2: Vue.js
> **Overview**: A progressive framework known for its approachability and excellent documentation. It can be adopted incrementally.
- **Pros**:
    - ✅ **Easy to Learn**: Considered one of the easiest modern frameworks to pick up.
    - ✅ **Flexibility**: Can be used as a lightweight library or a full-scale framework.
- **Cons**:
    - ❌ **Smaller Ecosystem**: Its library ecosystem is not as vast as React's.
    - ❌ **Flexibility as a Weakness**: Can lead to inconsistency if strict conventions are not enforced.

#### Option 3: React
> **Overview**: A JavaScript library for building UIs, maintained by Facebook. It uses a component-based architecture and a virtual DOM.
- **Pros**:
    - ✅ **Massive Ecosystem & Community**: A vast collection of libraries, tools, and tutorials.
    - ✅ **Component-Based**: Promotes reusability and modularity.
    - ✅ **Flexible**: Can be combined with other libraries to create a tailored solution.
    - ✅ **React Native Synergy**: Shares core principles and design patterns with React Native.
- **Cons**:
    - ❌ **"Framework Fatigue"**: The ecosystem evolves rapidly, requiring developers to stay up-to-date.
    - ❌ **JSX Learning Curve**: Writing HTML-like syntax in JavaScript can be a hurdle for newcomers.

### 🏆 **Final Choice: React**

**Justification**:
 - **Synergy with Mobile Strategy**: This is the most compelling reason. Choosing React for web allows us to use **React Native** for mobile, leveraging the same skills, logic, and even some UI components across both platforms.
 - **Developer Productivity**: This shared skillset significantly reduces development costs and accelerates time-to-market.
 - **Architectural Fit**: React efficiently manages its own state while communicating asynchronously with our Go REST API, fitting perfectly into our client-server model.

---

### 3. Mobile App Framework
A cross-platform mobile app will be built for iOS and Android to provide on-the-go access for users.

#### Option 1: Native Development (Swift/Kotlin)
> **Overview**: Building two separate applications using the official languages and tools provided by Apple and Google.
- **Pros**:
    - ✅ **Best Performance & Optimization**: Direct access to native device APIs.
    - ✅ **Seamless UI/UX**: Adheres perfectly to platform-specific design guidelines.
- **Cons**:
    - ❌ **High Cost and Time**: Requires developing and maintaining two separate codebases.
    - ❌ **Specialized Skills**: Requires proficiency in both Swift and Kotlin.

#### Option 2: Flutter
> **Overview**: A UI toolkit by Google for building natively compiled applications for mobile, web, and desktop from a single codebase using the Dart language.
- **Pros**:
    - ✅ **Great Performance**: Compiles to native ARM code.
    - ✅ **Expressive UI**: Rich set of customizable widgets.
- **Cons**:
    - ❌ **Dart Language**: Requires the team to learn a new, less common language.
    - ❌ **Ecosystem Maturity**: Younger and smaller ecosystem than React Native's.

#### Option 3: React Native
> **Overview**: A framework by Facebook for building native mobile apps using React. It allows developers to write most of their application in JavaScript.
- **Pros**:
    - ✅ **Code & Skill Reusability**: React developers can be immediately productive.
    - ✅ **Cost-Effective**: A single codebase reduces development time and cost.
    - ✅ **Large Community**: Extensive ecosystem with vast library support.
- **Cons**:
    - ❌ **Performance Gaps**: May not match the peak performance of a truly native app.
    - ❌ **Reliance on a Bridge**: Interactions between JavaScript and native features are not always direct.

### 🏆 **Final Choice: React Native**

**Justification**:
 - **Unifies the Frontend Stack**: Paired with React for web, React Native allows us to operate as a unified frontend team, maximizing resource utilization and minimizing the learning curve.
 - **Fit with Client-Server Architecture**: React Native is designed to be a "client" that consumes APIs, integrating seamlessly with our Go backend.
 - **Faster Time-to-Market**: We can develop and launch for both iOS and Android simultaneously.

---

### 4. Database
The database is the foundation of our Data Access Layer and needs to be reliable, performant, and capable of modeling our domain with relational integrity.

#### Option 1: MySQL
> **Overview**: A popular open-source relational database known for its reliability, ease of use, and strong community support.
- **Pros**:
    - ✅ **High Popularity & Support**: Widely used with extensive documentation.
    - ✅ **Proven Reliability**: Used by large enterprises like Facebook.
- **Cons**:
    - ❌ **Fewer Advanced Features**: Historically has lagged behind PostgreSQL in advanced SQL features.
    - ❌ **Licensing**: Owned by Oracle, which can be a concern for some organizations.

#### Option 2: MongoDB (NoSQL)
> **Overview**: A leading NoSQL, document-oriented database that stores data in flexible, JSON-like documents.
- **Pros**:
    - ✅ **Flexible Schema**: Easy to evolve the data model without migrations.
    - ✅ **Horizontal Scalability**: Designed to scale out across multiple servers easily.
- **Cons**:
    - ❌ **No Relational Integrity**: Does not enforce relationships at the database level.
    - ❌ **Complex Queries**: Operations requiring joins are more complex and inefficient.
    - ❌ **Transactional Limitations**: ACID transactions are more complex to implement.

#### Option 3: PostgreSQL
> **Overview**: A powerful, open-source object-relational database system known for its reliability, feature robustness, and performance.
- **Pros**:
    - ✅ **ACID Compliance & Relational Integrity**: Perfect for ensuring data consistency.
    - ✅ **Extensibility and Advanced Features**: Supports advanced data types (like JSONB), full-text search, and more.
    - ✅ **High Performance**: Strong support for complex queries and advanced indexing.
    - ✅ **Open Source**: Has a liberal open-source license and a vibrant community.
- **Cons**:
    - ❌ **Steeper Learning Curve**: Can be more complex to set up and optimize than MySQL.
    - ❌ **Fewer Basic Hosting Options**: Historically less common in cheap, basic hosting tiers.

### 🏆 **Final Choice: PostgreSQL**

**Justification**:
 - **Best Fit for Domain Model**: Our core objects—**Employee, Schedule, Rule, Event**—are inherently relational. PostgreSQL's strict model allows us to enforce integrity and ensure data consistency.
 - **Best of Both Worlds**: We can store flexible data using its superior **JSONB** support, giving us NoSQL-like flexibility within a robust, transactional relational environment.
 - **Performance and Reliability**: Its sophisticated query planner and advanced indexing meet our need for "enhanced query performance" and provide the battle-tested reliability our system requires.
 
---

### 5. Frontend Language
The choice of language for our React and React Native frontend is critical for ensuring code quality, developer productivity, and long-term maintainability.

#### Option 1: JavaScript 
> **Overview**: The standard language of the web and the default for the React Framework. It is dynamically typed and highly flexible, making it easy to get started.

- **Pros**:
    - ✅ **No Extra Tooling**: Doesn't require an additional compilation step beyond what's needed for modern JavaScript and JSX.
    - ✅ **Low Entry Barrier**: The most common language for web developers, allowing for easy of code straight away.
    - ✅ **Maximum Flexibility**: Allows for fast prototyping without the constraints of a type system.
- **Cons**:
    - ❌ **Lack of Type Safety**: Prone to common runtime errors which are difficult to trace and negatively affect reliability.
    - ❌ **Poor Refactoring**: Refactoring code is risky without a type system to verify changes across the codebase.
    - ❌ **Implicit Contracts**: It's hard to understand the expected data shape for props and API responses without runtime checks or documentation.

#### Option 2: TypeScript
> **Overview**: A statically typed version of JavaScript developed by Microsoft that compiles to plain JavaScript. It adds optional static types, classes, and interfaces.

- **Pros**:
    - ✅ **Strong Type Safety**: Types ensure that bugs are easily caught during development, long before the code reaches production.
    - ✅ **Superior Tooling**: Provides autocompletion, refactoring, and error-checking within code editors.
    - ✅ **Self-Documenting Code**: Type definitions make code easier to read and understand.
    - ✅ **Industry Standard**: Has massive adoption and a vast ecosystem of typed libraries.
- **Cons**:
    - ❌ **Steeper Learning Curve**: Developers new to static types may need some time to adjust.
    - ❌ **Build Complexity**: Adds a compilation step to the development workflow.

### 🏆 **Final Choice: TypeScript**

**Justification**:
- **Aligns with Maintainability**: Static typing is crucial for our **Maintainability** quality requirement. It prevents common bugs, makes refactoring safe, and ensures the codebase remains robust and easy to modify as it grows.
- **Enhances Team Collaboration**: In a team of five, clear type definitions for API responses and component props eliminate ambiguity and serve as enforceable contracts between different parts of the application.
- **Boosts Developer Productivity**: While there is a small initial learning curve, the benefits of superior autocompletion and compile-time error checking drastically reduce time spent on debugging.

---

### 6. CSS Framework

To ensure a consistent, responsive, and maintainable UI for our scheduling system.

#### Option 1: Component-Based Framework (e.g., Material-UI, Ant Design)
> **Overview**: Provides a library of pre-built, pre-styled, and fully functional React components (Buttons, Modals, Tables, etc.).

- **Pros**:
    - ✅ **Rapid Development**: Allows for building a functional UI very quickly by assembling ready-made components.
    - ✅ **Built-in Consistency**: Enforces a consistent design system out of the box.
    - ✅ **Accessibility**: Components are often built with accessibility and best practices in mind.
- **Cons**:
    - ❌ **Highly Opinionated**: Very difficult to customize components to match a unique visual design. Overriding styles is often complex.
    - ❌ **"Cookie-Cutter" Look**: Applications can look generic and similar to others using the same framework.
    - ❌ **Large Bundle Size**: Can add significant weight to the application, impacting performance.

#### Option 2: Plain CSS with SASS
> **Overview**: Writing custom CSS from scratch, augmented with a pre-processor like SASS for features like variables, nesting, and mixins.

- **Pros**:
    - ✅ **Complete Control**: No framework limitations. Every style is custom-written for the application's specific needs.
    - ✅ **Lean Output**: Results in the smallest possible CSS file, as only the required styles are written.
- **Cons**:
    - ❌ **Time-Consuming**: Requires reinventing common UI patterns and utilities, slowing down development.
    - ❌ **Maintenance Overhead**: Can lead to large, hard-to-manage CSS files where changes can have unintended side effects. Which works against the goal of Maintainability.
    - ❌ **Inconsistency**: Without a strict, self-enforced design system, it's easy for styles to become inconsistent across the app and between developers.

#### Option 3: Tailwind CSS

> **Overview**: A utility-first CSS framework that provides low-level utility classes to build completely custom designs directly.

- **Pros**:
    - ✅ **Highly Customizable**: Enables rapid development of custom designs without imposing a specific UI style.
    - ✅ **Excellent Maintainability**: Styles are embedded with the component, making them easy to find and change without causing unintended side effects.
    - ✅ **Performance**: Automatically removes all unused styles during the build process, resulting in the smallest possible production CSS file.
    - ✅ **Enforces Consistency**: Works from a predefined design configuration (for spacing, colours, etc.), ensuring visual consistency.
- **Cons**:
    - ❌ **Verbose Markup**: Can lead to long lists of classes in the HTML/JSX.
    - ❌ **Learning Curve**: Requires learning the utility class names.
    - ❌ **Elongated Class Names:** The styling for a component or feature may require a large number of styles applies to it making the "ClassName" extremely long in some instances.

### 🏆 **Final Choice: Tailwind CSS**

**Justification**:

- **Supports Usability & Flexibility**: Our system requires a highly graphical and intuitive UI. Tailwind provides the flexibility to build a completely custom, user-friendly design. This directly supports the client's **Flexibility Requirement**.
- **Maximizes Maintainability**: The utility-first approach prevents the creation of large, sprawling CSS files. Since styles are locally scoped to components making the codebase much easier and safer to update.
- **Improves Developer Velocity**: By eliminating the need to context-switch between TSX and CSS files and providing a consistent system for styling, Tailwind allows developers to build and iterate on UIs much faster.
- **Performance-Oriented**: The automatic purging of unused classes ensures our application is lightweight and loads quickly, which supports our **Performance** quality attribute.

---
### 💎 7. Overall Technology Stack

#### 💻 Frontend:

| Frontend Framework | Frontend Language | CSS Framework |
| ------------------ | ----------------- | ------------- |
| REACT              | Typescript        | Tailwind      |
#### 📟 Backend:

| Backend language |
| ---------------- |
| GO               |
#### 📲 Database

| Database   |
| ---------- |
| PostgreSql |

#### 💻 Mobile:
| Mobile Framework | Mobile Framework 2 | Mobile Language |
| ---------------- | ------------------ | --------------- |
| REACT Native     | Expo               | Typescript      |