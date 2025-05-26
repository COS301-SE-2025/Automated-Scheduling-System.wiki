# Automated Scheduling System Requirements Specification

## Table of Contents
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
	- [7. Architectural Requirements](#7-Architectural-Requirements)


## 1. Background & Motivation
In industries such as mining, worker safety and compliance depends heavily on strictly scheduled training and medical checks. However, many current systems have **hardcoded rules**, forcing companies to call in developers when a change is needed. This makes these systems inflexible and expensive to maintain. A more adaptable solution is needed. One that lets HR teams set up scheduling rules **without the use of code**. For larger companies, **manual scheduling is no longer practical**. Automating this process significantly boosts **reliability, efficiency, and compliance**. 

## 2. Introduction
This document will outline the requirements of the **Automated Scheduling System**. Expanding on it's purpose, functional and non-functional requirements and encompassing the systems outcomes and abilities. 


### 2.1 Purpose:
Our system's main goal will be to to automated the process of creating events, scheduling them and informing the relevant parties of the newly scheduled event. 


### 2.2 Project Scope
The system itself allows HR teams to pull data from external APIs, allowing the system to evaluate employee data and suggest events that HR can then approve for their employees. As well the suggested schedules, HR is able to create their own rules that determine schedules through a custom DSL that will be complex in it's underlying implementation but simple on the frontend. The system automatically notifies all the relevant parties and adds this event to a calendar. By storing rules externally in a database, our system is able to automatically schedule these events with minimal human involvement. It generates reports and keeps historical records, which are vital for audits and provide valuable insights into operations. This ultimately ensures long-term compliance and a safer workforce.

### 2.3 Objectives
Our primary objective is to deliver a **user-friendly system** that simplifies scheduling for HR teams. The system is designed to be **generic enough for broad application**, initially focusing on the mining sector but with the flexibility to be adapted to any organization or company. A core objective is to ensure that **no manual code alterations are needed** to modify the system's scheduling rules.


### 2.4 References
- Minutes taken in meetings for our capstone group
- Minutes taken during meetings with our client/mentor and AL.
- Automated Scheduling Capstone project proposal.
- McGraw Hill SOFTWARE ENGINEERING 2nd Edition by David C. Kung

## 3. User Stories
1. As a: **Generic user**  I want to:  **change my theme**  So that: **I can use either the dark or light mode of the system.**
2.  As an: **Admin** I want to: **See all employees**  So that I can: **Manage other employees.**
3.  As a: **Generic user** I want to: **Log in or register**  So that I can: **have access to the system.**
4.  As an: **Admin** I want to: **Fetch employee data from Oracle's API** So that I can: **have access their data and populate the systems databases.**
5. As a: **Generic user** I want to: **view my calendar** So that I can: **see upcoming scheduled events.**
6. As a: **Generic user** I want to: **log in or register using my sage account**  So that I can: **use the same credentials on multiple platforms.**
7. As a: **Generic user** I want to: **navigate the website** So that I can: **interact with different pages.**
8. As an: **Employee** I want to: **receive notifications via email or SMS** So that I can: **be notified when an event has be scheduled involving me.**
 
## 4. Functional Requirements
- R1 Users Authentication.
	- R1.1 Users should be able to login to the system
	- R1.2 Users should be able to sign up/register for the system.
	- R1.3 Users should be able to reset their pass word via email.
	- R1.4 Users should be able to logout of the system.
	- R1.5 Users should be able to sign in using their sage sign in credentials.
	- R1.6 Users should only be able to login if they are registered.
	- R1.7 Users should only be able to perform actions within the system if they are logged in.
- R2 System Customisation
	- R2.1 Users should be able to use different themes across the system.
		- R2.1.1 Users should be able to switch between a dark and light theme throughout the system.
- R3 Form Validation
	- R3.1 Users should be able to receive detailed error messages when they occur.
		- R3.1.1 Users should be prompted to enter their email again if their credentials are wrong.
		- R3.1.2 Users should be prompted to enter their passwords again if it does not meet the required password specifications.
		- R3.1.3 Users should be prompted to enter either their email or password again if either is incorrect.
		- R3.1.4 Users should be prompted to enter their email if they attempt to send a link to reset their password.
		- R3.1.4 Users should be prompted to enter the required fields if they have not entered any on a page.
- R4 Employee management
	- R4.1 Admins/HR teams should be able to view all employees within their business.
	- R4.2 Admins/HR teams should be able to search for an employee/s.
	- R4.3 Admins/HR teams should be able to filter their search by an employee respective data.
	- R4.3 Admins/HR teams should be able to add/remove employees from the company.
- R5 Calendar 
	- R5.1 Users should be able to view scheduled events on a calendar.
		- R5.1.1 Users should be able to view scheduled events on an integrated calendar such as google calendar.
	- R5.2 Admins/HR teams should be able to schedule events that are posted to the calendar.
		- R5.2.1 Admins/HR teams should be able add the relevant parties to the scheduled event.
			- R5.2.1.1 Events shown on the calendar should automatically notify the relevant parties via email or SMS.
- R6 Data retrieval 
	- R6.1 Admins/HR teams should be able to automatically pull employee data from an external API to populate the systems database.
		- R6.1.1 Admins/HR teams 
- R7 Website Navigation 
	- R7.1 Admin and Users should be able to view different pages by clicking on the navigation bar.
	- R7.2 Users should be able to interact with each page individually.
	- R7.3 Users should be able to see which page they are currently on via the navigation bar. 
- R8 Notifications
	- R8.1 Users should be able receive notifications of their scheduled events.
		- R8.1.1 User should be able to receive notifications via email.
		- R8.1.2 User should be able to receive notifications via SMS.

## 5. Core Requirements
The system will need to implement the following functionalities
1. Employee Data Integration – Fetch employee details from external APIs or HR systems for scheduling decisions. 
 2. Rule-Based Scheduling – Allow businesses to define scheduling rules via a custom DSL or rule system. 
 3. Automated Scheduling & Enforcement – Auto-schedule training and compliance checks without manual intervention, ensuring regulatory compliance. 
4. Notification System – Send SMS and/or email notifications to employees about their scheduled sessions. 
5. Admin UI for Rule Management – Provide a user-friendly interface for HR teams to configure scheduling rules without coding expertise. 
6. Basic Reporting On Compliance – Generate Compliances Reports.

## 6. Design Requirements 

The system will need include the following design features.

1. User-Friendly Interface – The system should provide an intuitive, simple interface for HR teams and employees, with minimal technical knowledge required to use it effectively. 
2. Built-In Calendar – Include a visual calendar for HR teams to view scheduled training and compliance checks, ensuring easy management of appointments. 
3. Issue Resolution in-App – If a scheduling conflict or issue arises, HR staff should be able to resolve it directly within the app without requiring external intervention. 
4. Visual Calendar Integration – Ensure Outlook/Google Calendar integration provides a visual view of scheduled appointments, but allow HR staff to resolve any conflicts directly in the system.




## 7. Architectural Requirements
### Quality Requirements:
We are using GitHub Actions for the following:
1. Go Unit tests.
2. React unit tests.
3. Automated releasing of binaries for Windows and Linux with GoReleaser.
4. We are running Go's gofmt tool to apply standard formatting so we have consistent formatting in our project.

### Design Patterns:
We plan on use Strategy pattern in the future for managing multiple API's with the same type of employee data. The user can select what API they want to use to retrieve data.
* React:
    1. State Reducer for authentication of users into the system
    2. Component based architecture, all UI is broken into components for example Sidebar and UserTable
* Go:
    1. Singleton: the dbInstance that is used to make database queries
    2. Our authentication middleware uses the Chain of Responsibility pattern


### Constraints
1. Time Constraints: We have to meet certain functional requirements for each demo, while balancing other uni coursework and assignments
2. Resource Availability: We don't have access to the various HR companies' API's, we need to sort this out with our client in order integrate with those APIs.
3. Team Collaboration: Working in a group of 5 requires effective communication and task delegation.
4. Budget Constraints: We don't have our own budget and need to rely soley on what our client can provide us. For example our client wants us to host the project on their own in-house server. 


## Technologies Requirements:
![React](https://img.shields.io/badge/react-61DAFB?style=for-the-badge&logo=react&logoColor=black)![](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)![Typescript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)


