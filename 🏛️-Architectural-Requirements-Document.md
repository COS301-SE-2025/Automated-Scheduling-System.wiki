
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

---

## 1. Architectural Design Strategy

In close collaboration with the client, the team established the system's **quality requirements**, which then guided all **design and architectural decisions**. Other strategies, such as decomposition and generating test cases, are continuously used throughout the development process to enable parallel development and meet functional needs. The core of the architectural design phase is centered on meeting the identified quality standards.

### Reasons for this choice:
1.  **Client-Centric Prioritization**: We prioritized architectural aspects when making our design and architectural decisions. This approach focused on client satisfaction by directly aligning the system's design with their quality and core requirements, including performance, modularity, and scalability. This also allowed us to effectively prioritize requirements.

2.  **Cost and Time Efficiency**: By clearly defining quality requirements upfront, we **avoided expensive reworks.** This focus streamlined development efforts, optimizing resource use and accelerating delivery.

3.  **Informed Architectural Choices**: These quality requirements directly led to **informed architectural choices**. They guided our technical decisions, such as selecting appropriate frameworks and libraries, and allowed us to implement **architectural patterns** that addressed the core system requirements from the initial design phase.

---

## 2. Architectural Strategies

- **Chosen Architectures**:
    - **Backend (Go API)**: A **Modular Monolith** architecture.
    - **Frontend (React) & Mobile (React Native)**: A **Client-Server** architecture.

- **Explanation of Client-Server Architecture**:
    - **Clients**: React Web App, React Native Mobile App.
    - **Server**: Go API.
    - **Communication**: REST APIs.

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

2.  **✅ [Availability]**
    > **Definition:** The system must be operational and accessible to users with minimal downtime, especially since rules are heavily involved with dates and times and need constant validation.
    >
    > **Test:** The core services must maintain **99.5% uptime**, excluding scheduled maintenance windows.

3.  **🚀 [Performance]**
    > **Definition:** The system must respond to user requests in a timely manner under expected loads. The backend must handle concurrent requests efficiently from different companies.
    >
    > **Test:** The API response time for 95% of read requests must be under **250ms**.

4.  **📈 [Scalability]**
    > **Definition:** The system must handle an increasing number of users and requests without significant performance degradation, such as when a new company registers.
    >
    > **Test:** The system must handle **100 concurrent requests per second** while maintaining the defined performance metrics.

5.  **🔧 [Maintainability]**
    > **Definition:** The system should be easy to modify, fix, and update. It must be generic enough for any company to use for their scheduling and event registration needs.
    >
    > **Test:** Achieve a **Cyclomatic Complexity score of less than 10** for 90% of methods/functions. Code coverage from automated tests must be **above 80%**.

---

## 4. Architectural Design and Patterns

### 4.1 Architectural Diagram

![Architecture_diagram](https://github.com/user-attachments/assets/64ad8de9-a2ee-4910-8880-0d1e52f261fb)

### 4.2 Architectural Patterns

#### System Overview
The Automated Scheduling System consists of 4 main systems:
-   **UI**:
    -   Web Application (React)
    -   Mobile Application (React Native)
-   **Backend API**:
    -   Connects the frontend to the Go backend for serving requests and responses.
-   **Database**:
    -   Our internal RDBMS used to manage employee data, create rules, schedules, and automate processes.
-   **Discon Database**:
    -   An external database containing company information for our system.

The frontend (Web or Mobile) uses a **Client-Server** architecture with a backend built as a **Modular Monolith**.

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

-   **3. Simplified Development and Debugging**: A developer can trace a request from the API endpoint through all layers within a single application and IDE. Database transactions are also straightforward, as an operation touching multiple domain objects can be wrapped in a single, ACID-compliant transaction.

### 4.3 Design Patterns
-   We plan to use the **Strategy** pattern in the future for managing multiple APIs with similar employee data types.
-   **React**:
    1.  **State Reducer**: For user authentication.
    2.  **Component-Based Architecture**: All UI is broken into reusable components (e.g., `Sidebar`, `UserTable`).
-   **Go**:
    1.  **Singleton**: For the `dbInstance` used to make database queries.
    2.  **Chain of Responsibility**: Used in our authentication middleware.

---

## 5. Architectural Constraints

### Client Constraints
- **Hosting Environment**: The final application is to be hosted on Discon's in-house server, which is unavailable during development. This makes it difficult to validate our performance metrics accurately.
- **Flexibility Requirement**: The application needs to be generic enough for any company to use for their specific business needs.

### Security Constraints
- **Data Sensitivity**: The application works with real company and employee data, requiring modern security standards to prevent information leaks or attacks.

### General Constraints
1.  **Time Constraints**: We must meet functional requirements for each demo while balancing other university coursework.
2.  **Resource Availability**: We lack access to various HR companies' APIs and need to coordinate with our client to integrate them.
3.  **Team Collaboration**: Working in a group of 5 requires effective communication and task delegation.
4.  **Budget Constraints**: We rely solely on what our client can provide. For example, hosting is dependent on their in-house server.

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