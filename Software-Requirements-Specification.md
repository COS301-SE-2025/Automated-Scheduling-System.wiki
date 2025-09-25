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
	- [4. User Characteristics](#4-User-Characteristics)
		- [4.1 Explanation of each User](#4.1-Explanation-of-each-User)
		- [4.2 Contrasting characteristics of HR, Admin and Employee users](#4.2-Contrasting-characteristics-of-HR-Admin-and-Employee-users)
	- [5. Functional Requirements](#5-Functional-Requirements)
	- [6. Core Requirements](#6-Core-Requirements)
	- [7. Design Requirements](#7-Design-Requirements)
	- [8.Wow Factors](#8-Wow-Factors)
	- [9. Technological Requirements](#9-Technological-Requirements)
	- [10 Diagrams](#10-Diagrams)
		- [10.1 Domain Model](#10.1-Domian-Model)
		- [10.2 Use Case](#10.1-Use-Case)
	- [11. External Service Contracts](#11.External-Service-Contracts)
	- [12. Internal Service Contracts](#12.Internal-Service-Contracts)

# 1. Background & Motivation
In industries such as mining, worker safety and compliance depends heavily on strictly scheduled training and medical checks. However, many current systems have **hardcoded rules**, forcing companies to call in developers when a change is needed. This makes these systems inflexible and expensive to maintain. A more adaptable solution is needed. One that lets HR teams set up scheduling rules **without the use of code**. For larger companies, **manual scheduling is no longer practical**. Automating this process significantly boosts **reliability, efficiency, and compliance**. 

# 2. Introduction
This document will outline the requirements of the **Automated Scheduling System**. Expanding on it's purpose, functional and non-functional requirements and encompassing the systems outcomes and abilities. 


### 2.1 Purpose:
Our system's main goal will be to automate the process of creating events, scheduling them and informing the relevant employees / job positions of the newly scheduled event. Along with providing the company with a custom rule builder for all business relate rules, allowing HR teams to ensure company compliance and improve event attendance.  

### 2.2 Project Scope
The system itself allows for a company to register with Discon and place their employee data with the Automated Scheduling System. HR is able to create their own rules that determine schedules through a custom rule system that will be complex in it's underlying implementation but simple to use and understand in the frontend. The system automatically notifies all the relevant parties and adds this event to a calendar. By storing rules externally in a database, our system is able to automatically schedule these events with minimal human involvement. It generates reports and keeps historical records, which are vital for audits and provide valuable insights into operations. This ultimately ensures long-term compliance and a safer workforce.

### 2.3 Objectives
Our primary objective is to deliver a **user-friendly system** that simplifies scheduling for HR teams. The system is designed to be **generic enough for broad application**, initially focusing on the mining sector but with the flexibility to be adapted to any organization or company. A core objective is to ensure that **no manual code alterations are needed** to modify the system's scheduling rules.

### 2.4 References
- Minutes taken in meetings for our capstone group
- Minutes taken during meetings with our client/mentor and AL.
- The demo we had with Discon Specialists at the start of September.
- Automated Scheduling Capstone project proposal.
- McGraw Hill SOFTWARE ENGINEERING 2nd Edition by David C. Kung

# 3. User Stories
1. As a: **Generic user**  I want to:  **change my theme**  So that: **I can use either the dark or light mode of the system.**
2.  As an: **Admin** I want to: **See all employees**  So that I can: **Manage other employees.**
3.  As a: **Generic user** I want to: **Log in or register**  So that I can: **have access to the system.**
4.  As an: **Admin** I want to: **Get employee data from another companies database** So that I can: **have access to their data and populate the systems databases.**
5. As a: **Generic user** I want to: **view my calendar** So that I can: **see upcoming scheduled events.**
6. As a: **Generic user** I want to: **navigate the website** So that I can: **interact with different pages.**
7. As an: **Employee** I want to: **receive notifications via email or SMS** So that I can: **be notified when an event has been scheduled involving me.**
8. As an: **Admin** I want to: **be able to add events to the calendar** So that I can: **have 1 or more events happening within the business.**   
9. As an: **Admin** I want to: **be able to remove events from the calendar** So that I can: **delete an event that may no longer be feasible for the business.**
10. As an: **Admin** I want to: **be able to edit events on the calendar** So that I can: **alter the details regarding an event if this is necessary.**
11. As an: **Generic user** I want to: **be able to view the landing page** So that I can: **see what capabilities the system has to offer.**
12. As a: **Generic user** I want to: **be able to see the help menu** So that I can: **see if there is any guide on how to use the system or if I can resolve my current issue using the help menu.**
13. As a: **Generic user** I want to: **be able to receive a reset password link**  So that I can : **reset my password if I forget my current one.**
14. As a: **Admin** I want to: **use the dashboard to see statistics throughout the system or reports** So that I can : **gauge how well the business is doing and if everyone is complying to the business rules.**
15. As a: **Generic User** I want to: **use the dashboard to see general functionalities of the system** So that I can : **get a better overview of the entire system.**
16. As an: **Admin or HR user**  I want to: **have a way to structure or store rules** So that: **the UI can load and save new rules.**
17. As an: **Admin or HR user**  I want to: **have a way to create new rules for the system** So that: **new events can be automatically scheduled based on these rules.**
18. As a: **Generic user** I want to : **See all my events laid out on a single page** so that I can : **see all my on events on a single page in a visually pleasing way.**
19. As an: **Admin or HR user**  I want to: **be able to edit or delete scheduled events** So that: **I can remove unwanted events or edit the existing details regarding an event.
20. As an: **Admin or HR user**  I want to: **be able to create custom event definitions** So that: **I can schedule actual events with custom event types.**
21. As an: **Admin or HR user**  I want to: **be able to create new or custom competencies** So that: **I can add new tasks/jobs that other employees need to complete.**
22. As an: **Admin or HR user**  I want to: **be able to edit or delete custom competencies** So that: **I can remove ones that have been completed or change the details of existing ones.**
23. As a: **Generic User** I want to: **use the mobile version of the system** So that I can : **view my events and schedules without having to log on to my computer.**
24. As a: **Generic User** I want to: **view the landing page of the app** So that I can : **see what the app has to offer and get an understanding of the overall system.**
25. As a: **User** I want to: **view the profile page** So that I can : **see which competencies I have completed and which competencies I am still required to complete.**
26. As a: **User** I want to: **view the visualisation tab on the profile page** So that I can : **see which competencies I have completed and which competencies I am still required to complete in the form of graphs and tables.**
27. As a: **Admin User** I want to: **view the compliance dashboard** So that I can : **see how compliant each job position is within my company in the form of graphs, charts, pdfs, csv files and the overall company compliance.**
28. As a: **Admin/HR User** I want to: **be able to assign employees to job positions** So that : **employees can become group together by their jobs.**
29. As a: **Admin/HR User** I want to: **be able to assign competencies to employees** So that : **employees can see what they need to complete or be competent at within the company.**

# 4. User Characteristics 
1. HR user 
2. Employee user 
3. Admin user
### 4.1 Explanation of each user
- **HR User** :
	- The main actors of the system that will be able to use majority of the systems functionalities, such as the rule system and scheduling events. They will also be able to manage Employees of the system (they will only be able to manage company specific users.)
- **Employee User** :
	- Another actor of the system, who will mainly use the system to check events on their calendar. They will also receive notifications through the system, whether it is an email or an SMS.
- **Admin User**
	- Another actor of the system, who will mainly use the system to to manage the other 2 users. They will have access to the users page which allows them to add people to the system so that they are able to sign up or remove those that no longer work for the company.

### 4.2 Contrasting characteristics of HR, Admin and Employee users

| **Criteria**                                  | **HR**                                                                                                                                                                                                                          | **Employee**                                                                                                                                                                   | Admin                                                                                                                                                                                |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Interface                                     | Interacts with the desktop version of the application via a web interface.                                                                                                                                                      | Interacts mainly with the mobile version of the system but they are also able to use the desktop version if necessary.                                                         | Interacts with the desktop version of the application via a web interface.                                                                                                           |
| Usage                                         | Creating rules for the business. Add employees to the system. Remove employees from the system. Schedule events. Add/Remove events from the calendar. Send out Emails/SMSs. Confirm their attendance to an event.               | View events on their calendar. Receive Emails/SMSs. Confirm their attendance to an event. View an overview of their events on the events page(Different to the calendar view). | Remove any types of users. Add any types of users, as well as being able to edit these users details. They will also be able to view all the features that HRs can.                  |
| Customisation                                 | Can customise how events are scheduled or what rules the system should be using to notify users of their relevant events, using the rule creation system. They can also change the theme of the application from light to dark. | Employees won't customise the system, except for the theme they use (light/dark.)                                                                                              | They will not typically customise anything within the system but may also have the option to use the a light or dark theme.                                                          |
| Reports and analysis                          | Will be able to see statistics on the dashboard page(Such as the percentage of people who are scheduled to be in events, vs those who actually attended the events.)                                                            | The dashboard statistics will not be shown to the employees.                                                                                                                   | Will be able to see statistics on the dashboard page(Such as the percentage of people who are scheduled to be in events, vs those who actually attended the events.)                 |
| User experience and<br>technical requirements | The HR user will only need to learn how to make business rules using the intuitive GUI. The HR user will not need to know any of the underlying implementation as to how these rules are implemented within the system.         | The employee users do not need any prior technical experience to use the system. They will only be using the system for it basic calendar, event, and email/sms services.      | The admin will not need to learn much about the system. they will be able to view the same system that HR does, but they will typically only need to know how to use the users page. |
# 5. Functional Requirements
- R1 Users Authentication.
	- R1.1 Users should be able to login to the system
	- R1.2 Users should be able to register for the system.
	- R1.3 Users should be able to reset their password via email.
	- R1.4 Users should be able to logout of the system.
	- R1.6 Admins should be able to sign up a new company with the system.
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
	- R5.6 Admins/HR teams should be able to edit event details.
	- R5.7 Users should be able to link the calendar to an external calendar (like google calendar)
	- R5.8 The system should populate the calendar with events
	- R5.9 All users should only be able to view events within their company.
		- R5.9.1 Generic users should only be able to view events that they are involved in.
		- R5.9.2 Admin users should be able to view events all events within the system.
		- R5.9.3 Users of a company should only be able to view events that are within their organisation/department.
- R6 Data population 
	- R6.1 Admins/HR teams should be able to add employees to the system by adding their credentials to the users database. 
	- R6.2 The system should be able to populate its own database based on the database the client provides to Discon when a company registers with them.
	- R6.3 The system should be able to automatically schedule events.
- R7 Notifications
	- R7.1 Users should be able receive notifications of their scheduled events.
	- R7.2 Users should be able to receive notifications when they reset their password.
	- R7.3 The system should be able to automatically send notifications according to schedules.
- R8 System Navigation & Information
    - R8.1 Users should be able to navigate to different pages within the system.
    - R8.2 Users should be able to view a landing page detailing the system's capabilities.
    - R8.3 Users should be able to access a help menu or guide for system usage and issue resolution.
- R9 Reporting & Dashboard
    - R9.1 Admins should be able to view system statistics and reports on a dashboard.
    - R9.2 Generic users should be able to view general system functionalities on a dashboard, such as their near future up coming events.
- R10 Business Rule Management
    - R10.1 Admins or HR users should be able to define and store business rules.
    - R10.2 The system's UI should be able to load and save new business rules.
    - R10.3 The system should be able use the business rules to suggest new possible events.
    - R10.4 The system should be able to link rules to actions that are triggered when rules complied with or violated.
    - R10.5 The system should be able to link rules to events.
    - R10.6 The system should be able to link rules to competencies.
    - R10.7 The system should be able to create rules that are based on dates and times.
    - R10.8 The system should be able to link rules to specific employees.
    - R10.9 The system should be able to create events that are reoccurring. 
- R11 Events Page
	- R11.1 Generic users should be able to view all of their events on a single page in a visually aesthetic manner.
	- R11.2 Admin users should be able to see all events within the system on their view of the events page.
	- R11.3 Admin users should be able to add, edit or delete events from the calendar page.
	-  R11.4 All users should only be able to view events within their company.
		- R11.4.1 Generic users should only be able to view events that they are involved in.
		- R11.4.2 Admin users should be able to view events all events within the system.
		- R11.4.3 Users of a company should only be able to view events that are within their organisation/department.
- R12 Event Definitions/Types Page
	- R12.1 Admin users should be able to create templates or types for all future events such as meetings, health checks, training, etc..
	- R12.2 Admin users should be able to edit or delete the event types.
	- R12.3 Admin user should be able to search or filter the event types on the event definitions page.
- R13 Competency Page (Competencies are task or jobs that employees are expected to complete within their companies.)
	- R13.1 Admin users should be able to view the competencies within the system on this page.
	- R13.2 Admin users should be able create new competencies for other employees.
		- R13.2.1 Admin users should be able create new types for the competencies, such as skill, licence or certifications.
		- R13.2.2 Admin users should be able edit/delete competency types.
	- R13.3 Admin users should be able edit/delete existing competencies.
	- R13.4 Admin users should be able to search or filter competencies by their types, names, status or description.
	- R13.5 Admin users should be able to link a competency to a job position
		- R 13.5.1 Admin users should be able to edit or delete competency and job links.
	- R13.6 Admin users should be to link a competency to a link a competency to a specific employee.
- R14 Competency/Job Matrix Management
	- R14.1 Admins should be able to view and manage job matrices, mapping competencies to roles.
	- R14.2 The system should allow linking competencies to specific job roles for scheduling and reporting.
	- R14.3 Admin users should be able to link competencies to specific employees. 
- R15 External to Internal Database Population
	- R21.1 The system should support database migrations from client databases. 
	- R 21.2 The system should support seeding.
	- R 21.3 The system should support schema generation.
- R16 Mobile App
	- R16.1 All users should be able to view their events.
	- R16.2 All users should be able to view their calendar.
	- R16.3 All users should be able to receive SMSs.
	- R16.4 All users should be able to view a login page on the mobile app.
	- R16.5 All users should be able to register using the mobile app.
	- R16.6 Admin users should be able to view all company events using the mobile app.
		- R16.6.1 Generic users should only be able to view all company events they have been scheduled for or events they have created themselves.
- R17 User Profile Page
	- R17.1 Users should be able to view their own profile page.
	- R17.2 The profile page should display the user's completed and pending competencies.
		- R17.3 The profile page should include graphical and tabular representations of competency status.
- R18 Competency Dashboard
	- R18.1 Admin users should be able view how compliant each job position with their company is.
	- R18.2 Admin users should be able view how many active competencies there are within their company.
	- R18.3 Admin users should be able view the total required competencies with their company.
	- R18.4 Admin users should be able view the total completed competencies with their company.
	- R18.5 Admin users should be able view the overall percentage compliance of their company.
	- R18.6 Admin users should be able view how many users have completed each competency.
	- R18.7 Admin users should be able view compliance trends over the last 12 months.

# 6. Core Requirements
The system will need to implement the following functionalities
1. Employee Data Integration – Integrating an existing companies employee data into the Automated Scheduling System through the use of staging tables. 
 2. Rule-Based Scheduling – Allow businesses to define scheduling rules via a custom DSL or rule system. 
 3. Automated Scheduling & Enforcement – Auto-schedule training and compliance checks without manual intervention, ensuring regulatory compliance. 
4. Notification System – Send SMS and/or email notifications to employees about their scheduled sessions. 
5. Admin UI for Rule Management – Provide a user-friendly interface for HR teams to configure scheduling rules without coding expertise. 
6. Basic Reporting On Compliance – Generate Compliances Reports.

# 7. Design Requirements 

The system will need to include the following design features.

1. User-Friendly Interface – The system should provide an intuitive, simple interface for HR teams and employees, with minimal technical knowledge required to use it effectively. 
2. Built-In Calendar – Include a visual calendar for HR teams to view scheduled training and compliance checks, ensuring easy management of appointments. 

# 8. Wow Factor 
- Based on the proposed wow factors listed by DISCON Specialists, we have opted to create a mobile application for employees where they will be able to:
	- View schedules
	- Receive notifications
	- Confirm their attendance
- To create the mobile application we have chosen to use React Native such that it is deployable to both android and IOS.     
- A visualisation system that allows users to view the required vs. completed competencies.
	- Something that allows admins to view overall company compliance and be able to see how compliant a company is through the user of graphs and pie charts.

 <h1 >9. Technological  Requirements</h1>
<div >
 <p>Frontend</p>
  <img src="https://skillicons.dev/icons?i=tailwindcss,typescript,react,vite"/>
<p>Backend</p>
    <img src="https://skillicons.dev/icons?i=go"/>
<p>Project Management & Deployment</p>
   <img src="https://skillicons.dev/icons?i=git,githubactions,npm,docker"/>
<p>Testing</p>
    <img src="https://skillicons.dev/icons?i=vitest"/>
</div>


# 10. Diagrams

### 10.1 Domain Model

#### Please open in a new tab for ease of viewing:
<img width="2000" height="900" alt="DEMO_3_DM_PNG" src="https://github.com/user-attachments/assets/75e5912e-a5d6-4b2b-8aba-cc2d1182289f" />

### 10.2 Use Cases

![data population use case](https://github.com/user-attachments/assets/a1cf184f-3340-4978-ba61-627f06ebbb24)
![employee management use case](https://github.com/user-attachments/assets/19f8ca4e-f598-4a06-92ed-fa3bc93979a2)
![system customisation use case](https://github.com/user-attachments/assets/f6462e8d-a9c3-452d-8c81-256d3c5399a7)
![Authentication use case](https://github.com/user-attachments/assets/2de6f3d6-78da-48b0-9c5b-032d622d2368)
![calendar events use case](https://github.com/user-attachments/assets/c8617161-fe18-4608-aa4c-6252224b4b64)

# 11. External Service Contracts:

- ### SMTP.gmal.com
	> Allows us to use Googles default routing server to send emails to users when they forget their password. Uses the SMTP protocol to talk to googles server that then forwards the email for us to the relevant user.

- ### SMS sending services
	> We are exploring our options for sending SMSs to users about their scheduled events. We plan to either set up our backend to send messages through WhatsApp and Telegram or to use sendmode.co.za.

- ### Hosting Services
	- Our client has said that the final product will be run using their in-house server which we have access to now for deployment testing. The specifications of the server are currently being tested.


***

# 12. Internal Service Contracts

## 📜 Common Conventions

*   **Protocol:** REST over HTTP/1.1
*   **Data Format:** `JSON` 
*   **Authentication:** JWT via `Authorization: Bearer <token>` on all protected endpoints.
*   **Headers:** `Content-Type: application/json` is required for all requests with a `POST` or `PATCH` body.
*   **Timeouts:**
    * The server implements reasonable HTTP read/write timeouts to prevent hanging requests.
*   **Error Envelope:** All services use a consistent error response structure.
    *   **Status Codes:**
        * `2xx`: Success
        * `400`: Bad Request / Validation Error
        * `401`: Unauthenticated (Missing or invalid JWT)
        * `403`: Unauthorized (Valid JWT, but insufficient permissions)
        * `404`: Not Found
        * `409`: Conflict (e.g., resource already exists)
        * `500`: Internal Server Error

---

## 🔑 Authentication Service

* **What it does:** Handles user identity, session management (JWT), and password-related flows.
* **Base Path:** `/api/auth`
* **Interaction:** The frontend `auth.ts` service interacts with these endpoints. The JWT returned upon login is used for all subsequent protected requests.

### Endpoints
*   `POST /register`
    * **Input:** `{ "username": "string", "email": "string", "password": "string" }`
    * **Output (201 Created):** `{ "id": "uuid", "username": "string", "email": "string", "role": "string" }`
*   `POST /login`
    * **Input:** `{ "emailOrUsername": "string", "password": "string" }`
    * **Output (200 OK):** `{ "token": "jwt_string", "user": { "id": "uuid", ... } }`
*   `GET /me` (Protected)
    *   **Input:** `Authorization: Bearer <token>` header.
    *   **Output (200 OK):** `{ "id": "uuid", "username": "string", "email": "string", "role": "string", "employeeNumber": "string" }`
*   `POST /forgot-password`
    *   **Input:** `{ "email": "string" }`
    *   **Output (202 Accepted):** `{ "message": "Password reset link sent." }`
    *   **Behavior:** Triggers the internal Email Service to send a reset link.
*   `POST /reset-password`
    *   **Input:** `{ "token": "reset_token", "newPassword": "string" }`
    *   **Output (200 OK):** `{ "message": "Password has been reset successfully." }`

## 👤 User Service

* **What it does:** Provides CRUD (Create, Read, Update, Delete) operations and lookup for user accounts.
* **Base Path:** `/api/users`
* **Interaction:** The frontend `userService.ts` interacts with these endpoints. All endpoints are protected and require a valid JWT.

### Endpoints
*   `GET /`
    *   **Query Params:** `?q=<search>&role=<Admin|User>&limit=<int>&offset=<int>`
    *   **Output (200 OK):** `{ "items": [User], "total": "integer" }`
*   `GET /:id`
    *   **Output (200 OK):** `{ User Object }`
*   `POST /` (Admin only)
    *   **Input:** `{ "username": "string", "email": "string", "role": "string", "employeeNumber": "string", "password?": "string" }`
    *   **Output (201 Created):** `{ User Object }`
*   `PATCH /:id` (Admin, or user modifying self)
    *   **Input:** `{ "username?": "string", "email?": "string", "role?": "string" }`
    *   **Output (200 OK):** `{ Updated User Object }`
*   `DELETE /:id` (Admin only)
    *   **Output (204 No Content):** No body.

## 🗓️ Event Definitions Service

* **What it does:** Manages the templates or "types" for events (e.g., a "First Aid Training" course).
* **Base Path:** `/api/event-definitions`
* **Interaction:** Used by the frontend `eventService.ts` and the event definition management UI.

### Endpoints
*   `GET /`
    *   **Query Params:** `?q=<string>&grantsCertificateID=<uuid>&limit=<int>&offset=<int>`
    *   **Output (200 OK):** `{ "items": [EventDefinition], "total": "integer" }`
*   `GET /:id`
    *   **Output (200 OK):** `{ EventDefinition Object }`
*   `POST /`
    *   **Input:** `{ "eventName": "string", "activityDescription?": "string", ... }`
    *   **Output (201 Created):** `{ EventDefinition Object }`
*   `PATCH /:id`
    *   **Input:** A partial `EventDefinition` object.
    *   **Output (200 OK):** `{ Updated EventDefinition Object }`
*   `DELETE /:id`
    *   **Output (204 No Content):** No body.

## 📅 Event Schedules Service

* **What it does:** Manages the scheduled instances of event definitions (e.g., "First Aid Training on Oct 26th").
* **Base Path:** `/api/event-schedules`
* **Interaction:** Used by the frontend `eventService.ts` and the main calendar/event pages.

### Endpoints
*   `GET /`
    *   **Query Params:** `?start=<ISODate>&end=<ISODate>&status=<...>&eventID=<uuid>&limit=<int>&offset=<int>`
    *   **Output (200 OK):** `{ "items": [EventSchedule], "total": "integer" }`
*   `GET /:id`
    *   **Output (200 OK):** `{ EventSchedule Object }`
*   `POST /`
    *   **Input:** `{ "customEventID": "uuid", "title": "string", "eventStartDate": "datetime", ... }`
    *   **Output (201 Created):** `{ EventSchedule Object }`
*   `PATCH /:id`
    *   **Input:** A partial `EventSchedule` object (e.g., to update status).
    *   **Output (200 OK):** `{ Updated EventSchedule Object }`
*   `DELETE /:id`
    *   **Output (204 No Content):** No body.

## 🏆 Competency Service

* **What it does:** Manages competency definitions (e.g., skills, licenses) and their relationships.
* **Base Path:** `/api/competencies`
* **Interaction:** Used by `competencyService.ts` and the competency management UI.

### Endpoints
*   `GET /`
    *   **Query Params:** `?q=<...>&type=<...>&source=<...>&active=<bool>&limit=<int>&offset=<int>`
    *   **Output (200 OK):** `{ "items": [Competency], "total": "integer" }`
*   `GET /:id`
    *   **Output (200 OK):** `{ Competency Object }`
*   `POST /`
    *   **Input:** `{ "competencyName": "string", "competencyTypeName": "string", ... }`
    *   **Output (201 Created):** `{ Competency Object }`
*   `PATCH /:id`
    *   **Input:** A partial `Competency` object.
    *   **Output (200 OK):** `{ Updated Competency Object }`
*   `DELETE /:id`
    *   **Output (204 No Content):** No body.

## 🏷️ Competency Type Service

*   **What it does:** Manages the catalogue of competency types (e.g., "Skill", "License", "Certification").
*   **Base Path:** `/api/competency-types`
*   **Interaction:** Used as a data source for filters and forms in the competency UI.

### Endpoints
*   `GET /` → **Output:** `{ "items": [CompetencyType], "total": "integer" }`
*   `GET /:typeName` → **Output:** `{ CompetencyType Object }`
* `POST /`
    - Input: { competencyName, description?, competencyTypeName, source, expiryPeriodMonths?, isActive? }
    - Output: 201 Created, Competency
- `PATCH /:id`
    - Input: The updated fields.
    - Output: 200 OK, `{ Updated Competency type }`
- `DELETE /:id`
    - Output: 204 No Content

## 👔 Job Position Service

* **What it does:** Manages the catalogue of job positions within a company.
* **Base Path:** `/api/job-positions`
* **Interaction:** Used by `jobPositionService.ts` and UI components for linking jobs to competencies.

### Endpoints
*   `GET /`
    *   **Query Params:** `?q=<string>&active=<bool>&limit=<int>&offset=<int>`
    *   **Output (200 OK):** `{ "items": [JobPosition], "total": "integer" }`
*   (CRUD endpoints `GET /:code`, `POST`, `PATCH`, `DELETE` follow standard patterns).

## 🔗 Matrix Service (Job-Competency Matrix)

* **What it does:** Links competencies to job positions as requirements (e.g., a "Forklift Operator" job requires a "Forklift License" competency).
* **Base Path:** `/api/matrix`
* **Interaction:** Used by `jobRequirementService.ts` and the Job-Competency linking UI.

### Endpoints
*   `GET /positions/:positionMatrixCode/requirements`
    *   **Output (200 OK):** `{ "items": [MatrixRequirement], "total": "integer" }`
*   `POST /positions/:positionMatrixCode/requirements`
    *   **Input:** `{ "competencyID": "uuid", "requirementStatus": "string", "notes?": "string" }`
    *   **Output (201 Created):** `{ MatrixRequirement Object }`
*   `PATCH /requirements/:customMatrixID`
    *   **Input:** `{ "requirementStatus?": "string", "notes?": "string" }`
    *   **Output (200 OK):** `{ Updated MatrixRequirement Object }`
*   `DELETE /requirements/:customMatrixID`
    *   **Output (204 No Content):** No body.

## ⚖️ Rule Engine Service

* **What it does:** Stores and evaluates business rules to enforce or suggest scheduling outcomes or send out relevant notifications. Rule evaluation is primarily an internal process.
* **Base Path (for managing rules):** `/api/rules`
* **Interaction:**
    * The backend Scheduling Service calls the rule engine package internally during schedule generation.
    * The frontend `RulesPage` uses these HTTP endpoints for CRUD operations on rules.

### Endpoints
*   `GET /` → **Output:** `{ "items": [Rule], "total": "integer" }`
*   (CRUD endpoints `GET /:id`, `POST`, `PATCH`, `DELETE` follow standard patterns for managing rule definitions).
*   `POST /evaluate` (For admin/dev testing)
    *   **Input:** `{ "context": { ...domain data... } }`
    *   **Output (200 OK):** `{ "results": [ { "ruleID": "uuid", "matched": "bool", ... } ] }`

## 📧 Email Service (Internal)

* **What it does:** Sends transactional emails (e.g., password resets, event reminders).
* **Access:** This is an internal backend module, not a public HTTP API. It is invoked directly by other services.
* **Interaction:** Called by the `AuthService` for password resets and by scheduling workflows for event-related notifications.

### Operations
*   `sendResetPassword(toEmail, resetLink)`
    *   **Input:** Email address and a unique reset URL.
    *   **Output:** Success/failure status.
*   `sendEventReminder(toEmail, scheduleDetails)`
    *   **Input:** Email address and event schedule data.
    *   **Output:** Success/failure status.