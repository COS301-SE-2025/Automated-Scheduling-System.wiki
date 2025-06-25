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
	- [9.Architectural Requirements](#9-Architectural-Requirements)
		- [9.1 Quality Requirements](#9.1-Quality-Requirements)
		- [9.2 Architectural Patterns](#9.2-Architectural-Patterns)
		- [9.3 Design Patterns](#9.3-Design-Patterns)
		- [9.4 Constraints](#9.4-Constraints)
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
Our system's main goal will be to automate the process of creating events, scheduling them and informing the relevant parties of the newly scheduled event. Along with providing the company with a custom rule builder for all business relate rules, allowing HR teams to ensure company compliance and improve event attendance.  


### 2.2 Project Scope
The system itself allows for a company to register with Discon and place their employee data with the Automated Scheduling System. From this the company is able to register their employees and start using the system. HR is able to create their own rules that determine schedules through a custom DSL that will be complex in it's underlying implementation but simple on the frontend. After the business have been created, the system will suggest events to the HR team that they can then approve for scheduling. The system automatically notifies all the relevant parties and adds this event to a calendar. By storing rules externally in a database, our system is able to automatically schedule these events with minimal human involvement. It generates reports and keeps historical records, which are vital for audits and provide valuable insights into operations. This ultimately ensures long-term compliance and a safer workforce.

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
4.  As an: **Admin** I want to: **Get employee data from another companies database** So that I can: **have access to their data and populate the systems databases.**
5. As a: **Generic user** I want to: **view my calendar** So that I can: **see upcoming scheduled events.**
6. As a: **Generic user** I want to: **log in or register using my sage account**  So that I can: **use the same credentials on multiple platforms.**
7. As a: **Generic user** I want to: **navigate the website** So that I can: **interact with different pages.**
8. As an: **Employee** I want to: **receive notifications via email or SMS** So that I can: **be notified when an event has been scheduled involving me.**
9. As an: **Admin** I want to: **be able to add events to the calendar** So that I can: **have 1 or more events happening within the business.**   
10. As an: **Admin** I want to: **be able to remove events from the calendar** So that I can: **delete an event that may no longer be feasible for the business.**
11. As an: **Admin** I want to: **be able to edit events on the calendar** So that I can: **alter the details regarding an event if this is necessary.**
12. As an: **Generic user** I want to: **be able to view the landing page** So that I can: **see what capabilities the system has to offer.**
13. As a: **Generic user** I want to: **be able to see the help menu** So that I can: **see if there is any guide on how to use the system or if I can resolve my current issue using the help menu.**
14. As a: **Generic user** I want to: **be able to receive a reset password link**  So that I can : **reset my password if I forget my current one.**
15. As a: **Admin** I want to: **use the dashboard to see statistics throughout the system or reports** So that I can : **gauge how well the business is doing and if everyone is complying to the business rules.**
16. As a: **Generic User** I want to: **use the dashboard to see general functionalities of the system** So that I can : **get a better overview of the entire system.**
17. As an: **Admin or HR user**  I want to: **have a way to structure or store rules** So that: **the UI can load and save new rules**
18. As a: **Generic user** I want to : **See all my events laid out on a page** so that I can : **see all my on events a single page in a visually pleasing way.**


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
	- R5.6 Admins/HR teams should be able to edit event details.
	- R5.7 Users should be able to link the calendar to an external calendar (like google calendar)
	- R5.8 The system should populate the calendar with events
- R6 Data population 
	- R6.1 Admins/HR teams should be able to add employees to the system by adding their credentials to the users database. 
	- R6.2 The system should be able to populate its own database based on the database provided by Discon when a company registers with them.
	- R6.3 The system should be able to automatically schedule events
- R7 Notifications
	- R7.1 Users should be able receive notifications of their scheduled events.
	- R7.2 Users should be able to receive notifications when they reset their password
	- R7.3 The system should be able to automatically send notifications according to schedules
- R8 System Navigation & Information
    - R8.1 Users should be able to navigate to different pages within the system.
    - R8.2 Users should be able to view a landing page detailing the system's capabilities.
    - R8.3 Users should be able to access a help menu or guide for system usage and issue resolution.
- R9 Reporting & Dashboard
    - R9.1 Admins should be able to view system statistics and reports on a dashboard.
    - R9.2 Generic users should be able to view general system functionalities on a dashboard.
- R10 Business Rule Management
    - R10.1 Admins or HR users should be able to define and store business rules.
    - R10.2 The system's UI should be able to load and save new business rules.
    - R10.3 The system should be able use the business rules to suggest new possible events.
- R11 Events Page
	- R11.1 Generic users should be able to view all of their events on a single page in a visually aesthetic manner.
	- R11.2 Admin users should be able to see all events within the system on their view of the events page.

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
3. Issue Resolution in-App – If a scheduling conflict or issue arises, HR staff should be able to resolve it directly within the app without requiring external intervention. 
4. Visual Calendar Integration – Ensure Outlook/Google Calendar integration provides a visual view of scheduled appointments, but allow HR staff to resolve any conflicts directly in the system.

# 8. Wow Factor 
- Based on the proposed wow factors listed by DISCON Specialists, we have opted to create a mobile application for employees where they will be able to:
	- View schedules
	- Receive notifications
	- Confirm their attendance
- To create the mobile application we have chosen to use React Native such that it is deployable to both android and IOS.       

 <h3 >9. Technological  Requirements</h3>
<div >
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

- ### Flowgear
	>Allows us to use create staging tables that we can use to import a companies employee data into our system.

- ### SMTP.gmal.com
	> Allows us to use Googles deafulte routing server to send emails to users when they forget their password. Uses the SMTP protocol to talk to googles server that then forwards the email for us to the relevant user.

- ### SMS sending services
	> We are exploring our options for sending SMSs to users about their scheduled events. We plan to either set up our backend to send messages through WhatsApp and Telegram or to use sendmode.co.za.

- ### Hosting Services
	- Our client has said that the final product will be run using their in-house server which we do not have access to. However for the purpose of  deploying our product on a server we will most likely be using a hosting service such as Firebase, Azure or aws.