# Automated Scheduling System Requirements Specification

# Table of Contents
- [Beta Testers Requirement Specification](#-Automated-Scheduling-System-Requirements-Specification)
	-  [1. Background](#1.-Background)
	- [2. Introduction ](#2-Introduction)
		- [2.1 Purpose](#2.1-Purpose)
		- [2.2 Project Scope](#2.2-Project-Scope)
		- [2.3 Objectives](#2.3-Objectives)
		- [2.4 References](#2.3-References)
	- [3. User Stories](#3-User-Stories)
	- [4. Functional Requirements](#4-Functional-Requirements)
	- [5. Core Requirements](#5-Core-Requirements)
	- [6. Design Requirements](#6-Design-Requirements)
	- [7.Wow Factors](#7-Wow-Factors)
	- [8.Architectural Requirements](#8-Architectural-Requirements)
		- [8.1 Quality Requirements](#8.1-Quality-Requirements)
		- [8.2 Architectural Patterns](#8.2-Architectural-Patterns)
		- [8.3 Design Patterns](#8.3-Design-Patterns)
		- [8.4 Constraints](#8.4-Constraints)
	- [9. Technological Requirements](#9-Technological-Requirements)
	- [10 Diagrams](#9-Diagrams)
		- [10.1 Domain Model](#10.1-Domian-Model)
		- [10.2 Use Case](#10.1-Use-Case)
	- [11. Service Contracts](#11.-Service-Contracts)

# 1. Background & Motivation
In industries such as mining, worker safety and compliance depends heavily on strictly scheduled training and medical checks. However, many current systems have **hardcoded rules**, forcing companies to call in developers when a change is needed. This makes these systems inflexible and expensive to maintain. A more adaptable solution is needed. One that lets HR teams set up scheduling rules **without the use of code**. For larger companies, **manual scheduling is no longer practical**. Automating this process significantly boosts **reliability, efficiency, and compliance**. 

# 2. Introduction
This document will outline the requirements of the **Automated Scheduling System**. Expanding on it's purpose, functional and non-functional requirements and encompassing the systems outcomes and abilities. 


### 2.1 Purpose:
Our system's main goal will be to automate the process of creating events, scheduling them and informing the relevant parties of the newly scheduled event. 


### 2.2 Project Scope
The system itself allows HR teams to pull data from external APIs, allowing the system to evaluate employee data and suggest events that HR can then approve for their employees. As well as the suggested schedules, HR is able to create their own rules that determine schedules through a custom DSL that will be complex in it's underlying implementation but simple on the frontend. The system automatically notifies all the relevant parties and adds this event to a calendar. By storing rules externally in a database, our system is able to automatically schedule these events with minimal human involvement. It generates reports and keeps historical records, which are vital for audits and provide valuable insights into operations. This ultimately ensures long-term compliance and a safer workforce.

### 2.3 Objectives
Our primary objective is to deliver a **user-friendly system** that simplifies scheduling for HR teams. The system is designed to be **generic enough for broad application**, initially focusing on the mining sector but with the flexibility to be adapted to any organization or company. A core objective is to ensure that **no manual code alterations are needed** to modify the system's scheduling rules.


### 2.4 References
- Minutes taken in meetings for our capstone group
- Minutes taken during meetings with our client/mentor and AL.
- Automated Scheduling Capstone project proposal.
- McGraw Hill SOFTWARE ENGINEERING 2nd Edition by David C. Kung

# 3. User Stories
1. As a: **Generic user**  I want to:  **change my theme**  So that: **I can use either the dark or light mode of the system.**
2.  As an: **Admin** I want to: **See all employees**  So that I can: **Manage other employees.**
3.  As a: **Generic user** I want to: **Log in or register**  So that I can: **have access to the system.**
4.  As an: **Admin** I want to: **Fetch employee data from Oracle's API** So that I can: **have access to their data and populate the systems databases.**
5. As a: **Generic user** I want to: **view my calendar** So that I can: **see upcoming scheduled events.**
6. As a: **Generic user** I want to: **log in or register using my sage account**  So that I can: **use the same credentials on multiple platforms.**
7. As a: **Generic user** I want to: **navigate the website** So that I can: **interact with different pages.**
8. As an: **Employee** I want to: **receive notifications via email or SMS** So that I can: **be notified when an event has been scheduled involving me.**
 
# 4. Functional Requirements
- R1 Users Authentication.
	- R1.1 Users should be able to login to the system
	- R1.2 Users should be able to register for the system.
	- R1.3 Users should be able to reset their password via email.
	- R1.4 Users should be able to logout of the system.
	- R1.5 Users should be able to sign in using their sage sign in credentials.
	- R1.6 Admins should be able to sign up their company.
- R2 System Customisation
	- R2.1 Users should be able to use different themes across the system.
		- R2.1.1 Users should be able to switch between a dark and light theme throughout the system.
- R3 Form Validation
	- R3.1 Users should be able to receive detailed error messages when they occur.
	- R3.2 Users should be prompted to re-enter their credentials if their credentials are wrong.
- R4 Employee management
	- R4.1 Admins/HR teams should be able to view all employees within their business.
	- R4.2 Admins/HR teams should be able to search for an employee/s.
	- R4.3 Admins/HR teams should be able to filter their search by an employee respective data.
	- R4.4 Admins/HR teams should be able to add employees from the company.
	- R4.5 Admins/HR teams should be able to remove employees from the company.
- R5 Calendar 
	- R5.1 Users should be able to view scheduled events on a calendar.
	- R5.2 Admins/HR teams should be able to create events that are to be scheduled.
	- R5.3 Admins/HR teams should be able to configure events.
	- R5.4 Admins/HR teams should be able to approve event scheduling.
	- R5.5 Admins/HR teams should be able to delete events.
	- R5.6 Users should be able to link the calendar to an external calendar (like google calendar)
	- R5.7 The system should populate the calendar with events
- R6 Data population 
	- R6.1 Admins/HR teams should be able to supply API keys. 
	- R6.2 The system should be able to pull employee data from an external APIs to populate employee information.
	- R6.3 The system should be able to automatically schedule events
- R7 Notifications
	- R7.1 Users should be able receive notifications of their scheduled events.
	- R7.2 Users should be able to receive notifications when they reset their password
	- R7.3 The system should be able to automatically send notifications according to schedules

# 5. Core Requirements
The system will need to implement the following functionalities
1. Employee Data Integration – Fetch employee details from external APIs or HR systems for scheduling decisions. 
 2. Rule-Based Scheduling – Allow businesses to define scheduling rules via a custom DSL or rule system. 
 3. Automated Scheduling & Enforcement – Auto-schedule training and compliance checks without manual intervention, ensuring regulatory compliance. 
4. Notification System – Send SMS and/or email notifications to employees about their scheduled sessions. 
5. Admin UI for Rule Management – Provide a user-friendly interface for HR teams to configure scheduling rules without coding expertise. 
6. Basic Reporting On Compliance – Generate Compliances Reports.

# 6. Design Requirements 

The system will need to include the following design features.

1. User-Friendly Interface – The system should provide an intuitive, simple interface for HR teams and employees, with minimal technical knowledge required to use it effectively. 
2. Built-In Calendar – Include a visual calendar for HR teams to view scheduled training and compliance checks, ensuring easy management of appointments. 
3. Issue Resolution in-App – If a scheduling conflict or issue arises, HR staff should be able to resolve it directly within the app without requiring external intervention. 
4. Visual Calendar Integration – Ensure Outlook/Google Calendar integration provides a visual view of scheduled appointments, but allow HR staff to resolve any conflicts directly in the system.

# 7. Wow Factor 
- Based on the proposed wow factors listed by DISCON Specialists, we have opted to create a mobile applications for employees where they will be able to:
	- View schedules
	- Receive notifications
	- Confirm their attendance
- To create the mobile application we have chosen to use React Native such that it is deployable to both android and IOS.       

# 8. Architectural Requirements
### 8.1 Quality Requirements:

- Performance,
	- The response time of the system should not exceed x (Need to clarify with client about their in house server speeds) seconds under typical workload.

- Reliability,
	- The system must operate continuously without unscheduled downtime during operational hours, except for planned maintenance windows.

- Scalability,
	- The system must be capable of handling a typical workloads of x(Also need to clarify with client) simultaneous inquiries

- Security,
	- The contents of the application should be protected from malicious attacks as well as protecting the privacy of its users. Currently all passwords stored in the database are hashed using bcrypt.

- Maintainability,
	- The system's codebase should be modular and adhere to widely accepted coding standards, making it easy for new developers to understand and modify.

- Usability,
	- The application should have a user friendly interface allowing users to easily navigate and understand the system.

### 8.2 Architectural Patterns

- **Proposed Architecture**:
	- We plan to use a **Modular Monolith** for the backend portion of our application (Go API) combined with a **Client-Server** architecture for the frontend (React) and mobile app (React Native).

-  **Explanation of Client-Server Architecture:**
	- Clients: React Web App, React Native Mobile App.
	- Server: Go API.
	- Communication through: REST APIs.

- **Explanation of Modular Monolith Architecture:**
	- **Presentation/API Layer** : Receives HTTP requests, validates input, and calls the appropriate service.
	- **Service/Application Layer** : Arranges the operations of the business(rules), uses domain entities, and interacts directly with the data access layer. It will also include the core scheduling logic, rule evaluation, and integration with external services.
	- **Domain Layer** : Defines the core business objects ( Employee, Schedule, Rule or an Event) and their associated logic. The Domain-Specific Language (DSL)/rule engine will specifically interact with these objects.
	- **Data Access Layer** : Handles all communication with the database and external APIs.
	- This will allow for the Go portion of our program to be deployed logically as a unit, but physically as interconnected layers.   

- **Database (PostgreSQL):**
	- Due to its standard relational database design. This will allow us to use proper indexing for enhanced query performance and enforce relational integrity.

### 8.3 Design Patterns:
We plan to use Strategy pattern in the future for managing multiple API's with the same type of employee data. The user can select what API they want to use to retrieve data.
* React:
    1. State Reducer for authentication of users into the system
    2. Component based architecture, all UI is broken into components for example Sidebar and UserTable
* Go:
    1. Singleton: the dbInstance that is used to make database queries
    2. Our authentication middleware uses the Chain of Responsibility pattern


### 8.4 Constraints
1. Time Constraints: We have to meet certain functional requirements for each demo, while balancing other university coursework and assignments
2. Resource Availability: We don't have access to the various HR companies' API's, we need to sort this out with our client in order to integrate with those APIs.
3. Team Collaboration: Working in a group of 5 requires effective communication and task delegation.
4. Budget Constraints: We don't have our own budget and need to rely solely on what our client can provide us. For example our client wants us to host the project on their own in-house server. 



 <h3 align="Center">9. Technological  Requirements</h3>
<div align="Center">
 <p>Frontend</p>
  <img src="https://skillicons.dev/icons?i=tailwindcss,typescript,react,vite"/>
<p>Backend</p>
    <img src="https://skillicons.dev/icons?i=go"/>
<p>Project Management & Deployment</p>
   <img src="https://skillicons.dev/icons?i=git,githubactions,yarn,docker"/>
<p>Testing</p>
    <img src="https://skillicons.dev/icons?i=vitest"/>
</div>


## 10. Diagrams

### 10.1 Domain Model
![Domain modal Final](https://github.com/user-attachments/assets/30195501-1084-407b-913f-1470dd98b3c9)

### 10.2 Use Cases

![data population use case](https://github.com/user-attachments/assets/a1cf184f-3340-4978-ba61-627f06ebbb24)
![employee management use case](https://github.com/user-attachments/assets/19f8ca4e-f598-4a06-92ed-fa3bc93979a2)
![system customisation use case](https://github.com/user-attachments/assets/f6462e8d-a9c3-452d-8c81-256d3c5399a7)
![Authentication use case](https://github.com/user-attachments/assets/2de6f3d6-78da-48b0-9c5b-032d622d2368)
![calendar events use case](https://github.com/user-attachments/assets/c8617161-fe18-4608-aa4c-6252224b4b64)

# 11.Service Contracts:
- ### ORACLE API 
	> Sends a request to the ORACLE API to retrieve their employees data. This data is then used to populate our databases and create users of the application.
	- ORACLE was identified by our client as one of the major external HR APIs that we will be using to pull data from, as a large number of companies use ORACLE's HR system to  manage and store their business data. Their API responses are also standardised, allowing us to create a generic solution. 
- ### SAGE API 
	> Sends a request to the SAGE API to retrieve their employees data. This data is then used to populate our databases and create users of the application.
	- SAGE was another external HR API identified by our client that we will be using to pull data from. This is due to the same reasons as ORACLEs API. A large number of companies store businesses data on the platform.
- ### SMTP.gmal.com
	> Allows us to use Googles deafulte routing server to send emails to users when they forget their password. Uses the SMTP protocol to talk to googles server that then forwards the email for us to the relevant user.

- ### SMS sending services
	> We are exploring our options for sending SMSs to users about their scheduled events. We plan to either set up our backend to send messages through WhatsApp and Telegram or to use sendmode.co.za.

- ### Hosting Services
	- Our client has said that the final product will be run using their in-house server which we do not have access to. However for the purpose of  deploying our product on a server we will most likely be using a hosting service such as Firebase, Azure or aws.