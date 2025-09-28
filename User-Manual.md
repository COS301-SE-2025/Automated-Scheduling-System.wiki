Of course. Here is the updated user manual with the new "Rules Engine" section added. The Table of Contents has been updated, and the new section has been placed logically at the end of the document.

# Automated Scheduling System - User Manual

Welcome to the user manual for the DISCON Specialists Automated Scheduling System. This guide will walk you through the main features and functionalities of the platform.

## Table of Contents
1.  [General Interface Elements](#general-interface-elements)
2.  [Landing Page](#1-landing-page)
3.  [Authentication (Login & Sign Up)](#2-authentication-login--sign-up)
    - [Resetting Your Password](#resetting-your-password)
4.  [Dashboard](#3-dashboard)
5.  [User Management](#4-user-management)
    - [Users List](#users-list)
    - [Add/Edit User Form](#addedit-user-form)
6.  [Calendar](#5-calendar)
    - [Calendar Views](#calendar-views)
    - [Add New Event Form](#add-new-event-form)
    - [Event Details Form](#event-details-form)
    - [Edit Event Form](#edit-event-form)
    - [Record Attendance Form](#record-attendance-form)
7.  [Events Page](#6-events-page)
8.  [Event Definitions (Event Templates)](#7-event-definitions-event-templates)
    - [Creating a new Event Definition](#creating-a-new-event-definition)
    - [Editing an existing definition](#editing-an-existing-definition)
    - [Adding an Event Definition through the Calendar](#adding-an-event-definition-through-the-calendar)
    - [Adding an Event Definition through the Events Page](#adding-an-event-definition-through-the-events-page)
9.  [Roles](#8-roles)
    - [Creating a new Role](#creating-a-new-role)
    - [Editing an Existing Role](#editing-an-existing-role)
10. [Competency Management](#9-competency-management)
    - [Edit Competency](#edit-competency)
    - [Prerequisites Popup](#prerequisites-popup)
    - [Job Link](#job-link)
    - [Manage Job Positions](#manage-job-positions)
    - [Manage Competency Types](#manage-competency-types)
    - [Add New Competency](#add-new-competency)
11. [Rules Engine](#10-rules-engine)
    - [The Canvas and Toolbox](#the-canvas-and-toolbox)
    - [The Rule Block](#the-rule-block)
    - [The Trigger Block](#the-trigger-block)
    - [The Conditions Block](#the-conditions-block)
    - [The Actions Block](#the-actions-block)
12. [Mobile Application](https://www.google.com/url?sa=E&q=%2311-mobile-application)
    - [The Mobile Dashboard](https://www.google.com/url?sa=E&q=%23the-mobile-dashboard)        
    - [The Mobile Calendar](https://www.google.com/url?sa=E&q=%23the-mobile-calendar)        
        - [Scheduling an Event](https://www.google.com/url?sa=E&q=%23scheduling-an-event)            
    - [The Mobile Events List](https://www.google.com/url?sa=E&q=%23the-mobile-events-list)        
        - [Event Details](https://www.google.com/url?sa=E&q=%23event-details)            
    - [The Mobile Event Definitions (All Types) Screen](https://www.google.com/url?sa=E&q=%23the-mobile-event-definitions-all-types-screen)        
        - [Creating an Event Definition](https://www.google.com/url?sa=E&q=%23creating-an-event-definition-mobile)            
        - [Editing an Event Definition](https://www.google.com/url?sa=E&q=%23editing-an-event-definition-mobile)            
        - [Event Definition Details](https://www.google.com/url?sa=E&q=%23event-definition-details)            
    - [The Employee Competency Profile](https://www.google.com/url?sa=E&q=%23the-employee-competency-profile)        
        - [Completed Competencies](https://www.google.com/url?sa=E&q=%23completed-competencies)            
        - [Required Competencies](https://www.google.com/url?sa=E&q=%23required-competencies)
---
## General Interface Elements

Throughout the application, you will find these common elements:

*   **Collapsible Sidebar (`<<` icon):** Located at the bottom left, this button allows you to expand or collapse the main navigation sidebar to maximize your screen space.
*   **Dark/Light Mode Toggle (Moon/Sun icon):** Located at the bottom right, this button switches the application's theme between light and dark mode for your viewing comfort.

---

## 1. Landing Page

The landing page provides a public-facing overview of the system's features.

![Landing page](https://github.com/user-attachments/assets/05e3b793-c3c5-4635-86df-2fce67fd7188)

*   **Orange Arrow:** The main "Welcome" page heading.
*   **Black Arrow:** Navigate to different pages using the side bar
*   **Blue Arrow:** The **Login** button, which takes you to the sign-in page.
*   **Green Arrow:** The **Sign Up** button, which directs you to the account creation page.
*   **Red Arrow:** The **`<<`** icon to collapse or expand the side navigation menu.

---
## 2. Authentication (Login & Sign Up)

The authentication page allows registered users to access the system.

![Auth page](https://github.com/user-attachments/assets/c3ee3c6c-5884-4fc9-80fb-dfbd6a84ed07)

*   **Green Arrow (Top-Left):** A **back button** to return to the previous page (the landing page).
*   **Black Arrow:** The **Email address** input field where you enter your registered email.
*   **Blue Arrow:** The **Forgot your password?** link. Clicking this will initiate the password reset process.
*   **Pink Arrow:** The **Sign in** button. Click this after entering your credentials to log into your account.
*   **Red Arrow:** A floating action button, likely for **Support** or help.

### Resetting Your Password

If you forget your password, you can reset it from the login page. This is the process for resetting your password:

![Forgot password](https://github.com/user-attachments/assets/348df397-3f04-4e9d-aaff-b4f7f6574ec1)

1.  Click the **Forgot your password?** link (indicated by the Blue Arrow on the login page).
2.  You will be directed to enter your account's email address and will receive a message with a link to reset your password.
3.  After clicking the link in your email, you will be taken to the "Reset your password" page.



*   **Red Arrows:** Enter your new password in the "Password" field and then enter it again in the "Confirm Password" field to verify.
*   **Green Arrow:** Click the **Reset Password** button to save your new password. You can now log in using your updated credentials.

> **Note:** The **Sign Up** page follows a similar layout to the login page, containing input fields for creating your account and a submission button.

---
## 3. Dashboard

After logging in, you will land on your personal dashboard, which provides a quick overview of your workspace.

![Dashboard](https://github.com/user-attachments/assets/5f67f76f-d167-4b70-ba31-f78218ee352a)

*   **Purple Arrow:** The **Your Upcoming Events** card displays a list of your most immediate future events and their scheduled times.
*   **Red Arrow:** The **Manage Users** card is a shortcut that navigates you to the User Management page.
*   **Green Arrow:** The **Logout** button, located in the top-right corner, securely logs you out of the application.

---
## 4. User Management

This section allows administrators to add, view, and manage all users within the system.

### Users List

![User page](https://github.com/user-attachments/assets/dd3debbe-da78-42d2-ad32-35348ebe4e67)

*   **Red Arrow:** The **Add User** button opens a form to create a new user profile.
*   **Black Arrows:** These dropdown menus allow you to **Filter** the user list by **Role** (e.g., Admin, User) or by **Status** (e.g., Active, Terminated).
*   **Orange Arrow:** The **Edit User** link, available on each user's row, opens a form to modify that specific user's details.
*   **Green Arrow:** This points to the main user table where all registered users are listed with their contact email, status, and role.

### Add/Edit User Form

This modal form is used for creating a new user or editing an existing one.

![Add user](https://github.com/user-attachments/assets/4688db11-69c1-40c9-966f-14f2015b5307)

*   **Red Arrows:** These are the primary input fields for user information: **Username**, **Email Address**, **Password**, and **Confirm Password**.
*   **Double-ended Red Arrow:** The **Application Role** dropdown menu is used to assign a permission level to the user (e.g., User or Admin).
*   **Black Arrow:** The **Cancel** button closes the form without saving any changes.
*   **Green Arrow:** The **Save Changes** button will create the new user or update an existing user's details.

---
## 5. Calendar

The calendar provides a visual representation of all events. You can view it by day, week, or month. The Calendar Page allows you to easily schedule events by clicking on a specific day or time.

##### How events link to other users.
- Events created by a generic user will not be visible to any other generic user.
- Generic users can only schedule events for themselves and no other user or job position.
- Generic users can only edit/delete events that they created themselves.
- Generic users will be able to see events they are scheduled for or are involved in.
- HR/Admin users can see all events created by any other user.
- HR/Admin users can create events for themselves as well as other users.
- HR/Admin users can edit/delete events for themselves as well as other users.

### Calendar Views

#### Month View
<img width="1400" height="717" alt="Calendar Month View" src="https://github.com/user-attachments/assets/34d26bdf-1e89-46fd-9a85-46fea6aa1829" />

- **Red Arrows** : The `<` and `>` icons can be used to change the current week that the Calendar shows and all the events within that week.
- **Purple Arrow** : The `Today` button can be clicked to change the current month view to the month which includes todays date.
- **Green Arrow** : This indicates which view of the Calendar you are currently in.
- **Red Box** : This indicates where scheduled events will be displayed on the month view of the Calendar.
- **Green box** : This is the area that a user can click and drag to select the start and end times for an event they may want to schedule. This will then open the schedule event menu with those times preselected for the start and end times.
	- Multiple days can be selected when clicking and dragging.
- **Purple Boxes** : These are events that span multiple days indicated by the `->` arrow icon next to the event's type. To view when the event actually ends a user can click on it to view more details and see the specific start and end times for it.
- **Blue Arrow** : The `Schedule Event` button can be clicked to open the menu that allows a user to schedule an event.
- **Black Arrow** : The `Create New Event Types` button allows a user to create an event type from the Calendar Page using the same pop up menu as described under the `Creating a new Event Definition` section.

#### Week View:
<img width="1618" height="838" alt="Calendar Week View" src="https://github.com/user-attachments/assets/4b25b739-237c-41b8-a360-eacd79efdd04" />

- **Green Arrows** : The `<` and `>` icons can be used to change the current week that the Calendar shows and all the events within that week.
- **Purple Arrow** : The `Today` button can be clicked to change the current week view to the week which includes todays date
- **Pink Arrow** : This indicates which view of the Calendar you are currently in.
- **Black arrows** : These are events have been scheduled. To view more details about the event a user can click on it.
- **Pink Box** : This is the area that a user can click and drag to select the start and end times for an event they may want to schedule. This will then open the schedule event menu with those times preselected for the start and end times.
- **Blue Arrow** : The `Schedule Event` button can be clicked to open the menu that allows a user to schedule an event.

#### Day view
<img width="1610" height="676" alt="Calendar Day View" src="https://github.com/user-attachments/assets/5b762994-aa28-41bb-af9a-533d213e3437" />

- **Black Arrows** : The `<` and `>` icons can be used to change the current week that the Calendar shows and all the events within that week.
- **Purple Arrow** : The `Today` button can be clicked to change the current day view to todays date.
- **Blue Arrow** : The `Schedule Event` button can be clicked to open the menu that allows a user to schedule an event.
- **Blue Arrow** : The `Create New Event Types` button allows a user to create an event type from the Calendar Page using the same pop up menu as described under the `Creating a new Event Definition` section.
- **Green Arrow** : This indicates which view of the Calendar you are currently in.
- **Green Box** : This indicates how events will be displayed within the day view of the Calendar. To view more details about the event a user can click on it.
- **Red Box** :This is the area that a user can click and drag to select the start and end times for an event they may want to schedule. This will then open the schedule event menu, with those times preselected for the start and end times.

### Add New Event Form

This form appears when you click the `Schedule Event` button or an empty time/day slot.

<img width="765" height="687" alt="Add new event" src="https://github.com/user-attachments/assets/3bafdcaa-bca6-4159-ba11-2c49777b41c2" />

*   **Red Arrows:** These point to the various fields for creating an event:
    *   **Event Title:** The name of the event.
    *   **Event Type:** The Event Definition (event type) for this scheduled event.
    *   **Employees**: HR/Admin users choose which employees should be linked to this event. Those employees that should be attending this event.
    *   **Job Position**: HR/Admin users choose which job positions are should be linked to this event. This will automatically select all of the employees that are associated with that job position.
    *   **Start Date & Time:** A date picker for the event's start time.
    *   **End Date & Time:** A date picker for the event's end time.
*   **Black Arrow:** A colour picker used for the event's actual colour that displays on the Calendar in case users want to select custom colours for events for a better visual hierarchy.
*   **Green Arrow:** The `Schedule Event` button creates the event and adds it to the calendar.
*   **Purple Arrow**: The `Cancel` button can be clicked to not schedule the event and return back to the Calendar Page.

### Event Details Form

The event details form shows all the parts that make up a scheduled event in a nice format such that user can view all the details regarding the event.

<img width="667" height="686" alt="editDetails of an event" src="https://github.com/user-attachments/assets/0aa4d84a-c402-40d2-b8d0-4ce11fa51f2e" />

- **Red Arrows:**
	- **Title** : The name of the scheduled event.
	- **Event Type** : The event definition that links to the competency this event fulfils and what the type for the scheduled event is.
	- **Start** : The start date and time of the scheduled event.
	- **End** : The end date and time of the scheduled event.
	- **Location** : The place where the the actual event is taking place.
	- **Status** : What the event's status currently is. It can be `Scheduled` , `Confirmed` , `Completed` or `Cancelled`.
	- **Created on** : The date and time that the event was created on.
	- **Targets** : The number of employees / job positions that are related.
	- **Employees** : Which employees are linked to the event and are set to attend it.
	- **Positions** : Which job positions are linked to the event and are set to attend it.
	- **Max Attendees** : The maximum number of employees that may attend the event.
	- **Min Attendees** : The minimum number of employees that should attend the event.
- **Black Arrow** : The `Edit` button can be clicked to view the `edit scheduled event` form
- **Green Arrow** : The `Delete` button can be clicked to remove the event from the system and the Calendar.
- **Blue Arrow** : The `Close` button can be clicked to close the details page and return the Calendar Page.


### Edit Event Form

Everything on the edit form is the exact same as the add form for scheduling an event, however the Record attendance button shows up when the edit button on the event's details menu is clicked.

<img width="762" height="687" alt="edit event form" src="https://github.com/user-attachments/assets/9cea4cc7-aaaa-42cb-8c57-a7d13f9ad827" />

- **Black Arrow**: The record Attendance button can be clicked to open the attendance menu where employees who were linked to this event (or job positions) can be recorded as attending the event.

### Record Attendance Form
The attendance form pops up when the `Record Attendance` button is clicked. This is where an Admin or HR user can record the attendance of an employee that attended an event. If a competency is linked to this scheduled event then the employees that attended it will be granted with fulfilling that competency.

<img width="445" height="324" alt="Attendance Form" src="https://github.com/user-attachments/assets/a32a2d48-81e9-449c-b138-378ad4cdb06e" />

- **Black Arrows** : These are the employees that were linked to this event and can be ticked off as attending this event.
- **Red Arrow** : This indicates whether an employee already has fulfilled the competency linked to this event.
- **Blue Arrows** :
	- **Close** : The `Close` button can be clicked to return back to the `Edit Scheduled Events` menu.
	- **Save Attendance** : The `Save Attendance` button can be clicked to formally save which employees attended the event.
- **Green Arrow** : The `Mark all` button can be clicked to automatically mark all employees as having attended the event.
- **Purple Arrow** : The `Clear` button can be clicked to clear all of the currently marked employees. (Mainly used if a user clicks the mark all button on accident.)

---

## 6. Events Page

The Events page displays all company events in a card-based list format, providing a different way to view and manage scheduled activities and view events more easily all within one page.

All the functionalities of the events page are the same as the Calendar Page as well as the menus that pop up when the `edit`, `delete` or view `icons` are clicked.

<img width="1642" height="535" alt="Events Page full" src="https://github.com/user-attachments/assets/1ec946e5-47a5-440c-bf0f-296056229871" />

- **Red Arrow** : The `Schedule Event` button can be clicked to access the `Schedule New event` menu where specific details about an event can be input.
- **Black arrow** : The `Create New Event Types` button can be clicked to access the `Add New Event Definition` menu where a new event type can be created.
- **Green Arrows**
	- **Eye Icon** : The eye icon can be used to the event details menu to see all event details.
	- **Pencil Icon** : The pencil icon can be used to edit the current event's details and access the `Edit Scheduled Event` menu
	- **Trashcan Icon** : The Trashcan icon can be used delete a scheduled event.
- **Purple Box** : This section shows a scheduled event as a card with the Start Date and Start time as well as its type and the title of the event.

---

## 7. Event Definitions (Event Templates)
The Event Definitions Page is used to create custom event types or templates that scheduled events can be based off. These definitions are linked to competencies, which allows HR or admin users to then fulfil the competencies by linking them to an event definition.

Generic user also have access to the event definitions page, however they will not be able to see event definitions created by other users and will not be able to link any competencies to their personally created event definitions.

<img width="1654" height="746" alt="eventDefintionsPage" src="https://github.com/user-attachments/assets/8544ef7b-6b01-468d-ae5d-f1f7d9a02255" />

 - **Red arrow** : The Add Definition button can be clicked to create a new event definition.
 - **Orange arrow** : The filter allows the user to filter existing event definitions by their Facilitator (The person who created the definition.)
 - **Black arrow** : The search bar allows users to search for existing event definitions by their name or description.
 - **Green Arrows** : Each Event Definition can be edited or deleted. However if an event definition is currently being used in a scheduled event then it may not be deleted, only edited.

### Creating a new Event Definition

<img width="509" height="596" alt="event_def_create_Modal" src="https://github.com/user-attachments/assets/e5537b1c-438d-4ca7-923f-db5493658055" />

- **Black Arrow** : Every event definition requires a name to be created and this shows up as the event type when creating a scheduled event.
- **Red Arrow** : An optional description can be provided to provide further insight into what this definition does or links to.
- **Green Arrow** : All event definitions require a standard duration for how long the event usually lasts or for how many days it spans.
- **Blue Arrow** : An optional field that can specify who the event definition was facilitated by. (who created the definition.)
- **Purple Arrow** : An optional field that allows HR/Admin users to link this custom event definition to an existing active competency such that events can be scheduled to for users or Job positions to fulfil this competency.

### Editing an existing definition

<img width="514" height="596" alt="edit_event_def" src="https://github.com/user-attachments/assets/a9d4700c-42a9-49cf-ae48-e8dd488eddb6" />

- When the pencil Icon is clicked on the `Event Definitions` Page this is the menu that will pop up. It loads with the currently saved details of the event definition, which can all then be edited and saved using the `Save Defintion` button.

### Adding an Event Definition through the Calendar

<img width="1596" height="293" alt="Calendar linking to event types" src="https://github.com/user-attachments/assets/bc90926c-c32a-4747-beca-d577a547807f" />

- **Black Arrow** : The `Create New Event Types` button allows a user to create an event type from the Calendar Page using the same pop up menu as described under the `Creating a new Event Definition` section.

### Adding an Event Definition through the Events Page

<img width="1613" height="283" alt="events Page linking to event types" src="https://github.com/user-attachments/assets/437567c0-5b93-43c6-bcf3-8e7c6a5cf63e" />

- **Black Arrow** : The `Create New Event Types` button allows a user to create an event type from the Events Page using the same pop up menu as described under the `Creating a new Event Definition` section.

---

## 8. Roles
Roles are only accessible to admin users. The roles page provides the admin user with a visual representation of what permissions different roles are linked to. The admin user is then able to edit existing permissions for existing roles, or create a new role for the system.

The permission section is what pages or services a role has access to within the system such as competencies or events.

All Roles or future roles created within the system have access to the base requirements of the system. That being: `The Dashboard`, `Calendar` , `Events` and `Event Definitions`.

<img width="1665" height="668" alt="Roles" src="https://github.com/user-attachments/assets/ebe7e6a4-ebe3-4c21-a16b-ff0ac45c829c" />

- **Black Arrow** : The `New Role` button can be clicked to bring up the pop up menu for creating a new role and assigning permissions to that role.
- **Red Arrow** : Admin users are able to search for existing roles based on their names or descriptions.
- **Green Box** : The permissions section of the table indicates what each role has access to within the system.
- **Purple Arrow** : All details regarding a role such as the permissions assigned to it can be edited by clicking on the pencil icon.

### Creating a new Role

<img width="573" height="540" alt="Adding a new Role" src="https://github.com/user-attachments/assets/18a462ee-9132-41da-a86d-f09f793e3c00" />

- **Black Arrow** : All Roles require a name such that they can be referenced throughout the system.
- **Red Arrow** : An optional description can be provided to provide further insight into what this Role does or who it links to.
- **Purple Arrow** : These are the default permissions that every role within the system has access to.
- **Green Box** : These are the customisable permissions that are optional for a new role. These may or may not be assigned by an admin user to the Role they are creating.

### Editing an Existing Role

<img width="574" height="544" alt="Edit_existing_Role" src="https://github.com/user-attachments/assets/ac98dfd7-781b-495d-8650-33b47822bd74" />

- When the pencil Icon is clicked on the `Roles` Page this is the menu that will pop up. It loads with the currently saved name, description and assigned permissions of the Role. These details can then all then be edited and saved using the `Save Changes` button.

---

## 9. Competency Management

<img width="918" height="469" alt="Screenshot 2025-08-20 094842" src="https://github.com/user-attachments/assets/aba9de18-7585-45a8-9fd6-d3959858e169" />

- **Black arrows:** These dropdowns allow searching by **name** or **description** and filtering by **Type** (e.g., Skill or Certification) or **status** (Active or inactive).
- **Red arrow**: Popup to edit user, available on each user's row.
- **Yellow arrow**: **Deactivates** or **reactivates** the competency, depending on the current **Status**.
- **Pink arrow**: Allows a competency to be linked as a **prerequisite** to the selected competency through a popup.
- **Grey arrow:** Allows a **job** to be linked to a competency through a popup.
- **Green arrow**: A popup to allow the **management** and **creation** of job positions.
- **Blue arrow**: A popup to allow the **management** and **creation** of competency types.
- **Purple arrow**: A popup that allows a **new competency** to be added.
- **Brown arrow**: A **help bar** that will display on hover to give information about the page.

### Edit Competency
<img width="795" height="732" alt="Edit_competency" src="https://github.com/user-attachments/assets/257b18a1-eb9a-4555-b2a8-0f98e3dece99" />

- **Red arrows:** Primary **input** for the user, allowing them to alter existing values relating to the competency.
- **Blue arrow**: **Cancel** the operation to leave the competency as is.
- **Green arrow**: **Save changes** made to the competency.

### Prerequisites Popup
<img width="532" height="339" alt="Screenshot 2025-08-20 095043" src="https://github.com/user-attachments/assets/41b6b94f-6b3c-4257-bde4-e721759db69b" />

- **Red arrow**s: Allows **selection of competencies** as prerequisites and to be added to the prerequisites of this competency.
- **Green arrow**: Competency that has already been **selected as a prerequisite**.
- **Purple arrow**: **Remove competency** as a prerequisite.


<img width="416" height="353" alt="Screenshot 2025-08-20 095155" src="https://github.com/user-attachments/assets/8c4c00f5-7c87-4ea3-adab-f00613bfdd50" />

- **Black arrow**: **dropdown** showing the competencies that can be **selected** as a prerequisite.

### Job Link
<img width="848" height="234" alt="Screenshot 2025-08-20 095313" src="https://github.com/user-attachments/assets/9bf4d33f-8409-4f7d-a17d-2e61af360fde" />

- **Black arrow**: **dropdown** to **select** a job to link to this competency.
- **Red arrows**: Jobs **already linked** to this competency.
- **Green arrow**: **Remove** job link from competency.

### Manage Job Positions
<img width="596" height="392" alt="Screenshot 2025-08-20 095650" src="https://github.com/user-attachments/assets/57bea241-078f-46b2-821e-cbb524ad65fe" />

- **Red arrows**: Primary user input including **Position Matrix Code, Job Title and Description of job**.
- **Green arrow**: Add the new position as a job.
- **Blue arrow**: Existing job positions.

### Manage Competency Types
<img width="871" height="537" alt="Screenshot 2025-08-20 103122" src="https://github.com/user-attachments/assets/775a8cb2-336c-41ad-8d64-753b2f306ef7" />

- **Red arrows**: Primary user input including the **name of the type** and the **description**.
- **Green arrow**: Add type to competency types.
- **Blue arrow**: Types already added as competency types.

### Add New Competency

<img width="898" height="800" alt="Screenshot 2025-08-20 103151" src="https://github.com/user-attachments/assets/ff32f70f-d033-4b33-820b-88988254f313" />

- **Red arrows**: Primary user input including **competency name, description, competency type, expiry period in months and status**.
- **Green arrow**: Button to save new competency.
- **Blue arrow**: Button to cancel the operation, i.e. no new competency will be added.

---

## 10. Rules Engine

The Rules Engine allows you to create automated workflows. A rule is composed of a **Trigger**, optional **Conditions**, and one or more **Actions**. When the trigger event occurs, the system checks the conditions, and if they are met, it performs the specified actions.

**Canvas Controls:**
*   Use the **scroll wheel** on your mouse to zoom in and out.
*   **Click and drag** on an empty part of the canvas to pan and move your view.

### The Canvas and Toolbox

The Rules Engine uses a visual, drag-and-drop interface. You build rules by adding blocks from the Toolbox at the top of the screen onto the canvas and connecting them.

<img width="1402" height="762" alt="drag and drop all blocks" src="https://github.com/user-attachments/assets/62fa0376-50aa-4a75-8b42-d7db1d04b100" />

*   **Toolbox:** The area at the top contains the four types of blocks you can use:
    *   **Rule Block (Blue Arrow):** The core block that you name and connect everything to.
    *   **Trigger Block (Orange Arrow):** Defines what event starts the rule.
    *   **Conditions Block (Green Arrow):** Defines the criteria that must be met for the action to occur.
    *   **Actions Block (Pink Arrow):** Defines what the system does when the rule runs successfully.
*   **Canvas:** The dotted grid area where you build and connect your rule blocks.

### The Rule Block

The Rule Block is the central component of any automation. Every other block must connect to it.

<img width="1401" height="760" alt="Linking and deleting nodes" src="https://github.com/user-attachments/assets/87468fca-ef16-458f-8949-aa79f6347507" />

<img width="1402" height="762" alt="renaming rule" src="https://github.com/user-attachments/assets/a66abc5a-0a3c-447c-97ae-1120b02bdfbe" />

*   **Black Arrow:** To connect blocks, click and drag from the small circle on the edge of one block to the circle on another.
*   **Red Arrow (center):** Click inside the Rule Block to give your rule a descriptive name.
*   **Red Arrows (corners):** Each block has a **trashcan icon** in its top-right corner. Click this to delete the block from your canvas.

### The Trigger Block

The Trigger Block specifies the event that will initiate the rule. A rule will only run when its specific trigger event happens in the system.

<img width="1407" height="762" alt="selecting trigger type" src="https://github.com/user-attachments/assets/3a210ad8-f0a2-4505-9982-03e0ff0d9ea4" />

*   **Green Arrow:** Select the **Trigger type** from this dropdown menu. This defines the category of event to listen for, such as a `Job Position` being created or a `Scheduled Event` being updated.
*   The **Parameters** section below the trigger type allows you to specify the exact operation, such as `create`, `update`, or `delete`.


*This is an example of the available trigger types you can select.*

<img width="490" height="440" alt="selecting trigger types" src="https://github.com/user-attachments/assets/d97919fe-f299-44bf-a71f-59065201403e" />

### The Conditions Block

The Conditions Block allows you to add logic to your rule. Actions will only be performed if the conditions you set here are true. This block is optional; if no conditions are set, the actions will run every time the trigger event occurs.

<img width="591" height="295" alt="Condition block" src="https://github.com/user-attachments/assets/10fdef36-c704-467f-8d6c-87c7fcfb98eb" />

*   **Pink Arrow:** The attribute dropdown. Select the data field you want to check (e.g., `competency.IsActive`).
*   **Green Arrow:** The operator dropdown. Choose the comparison you want to make (e.g., `isTrue`, `is equal to`, `contains`).
*   **Purple Arrow:** The value field. Enter the value you want to compare the attribute against.
*   **Red Arrow:** Click the **`+`** icon to add another condition line.
*   **Blue Arrow:** Click the **`x`** icon to remove a specific condition line.

### The Actions Block

The Actions Block defines what the system should do when the trigger fires and all conditions are met. You can add multiple actions to a single rule.

<img width="690" height="402" alt="Actions" src="https://github.com/user-attachments/assets/24619aad-537d-432f-a86c-fdd8d13f83f5" />

*   **Green Arrow:** Select the **Type** of action to perform, such as `Send Notification`.
*   **Blue Arrow:** Fill in the **Parameters** for the selected action. For a notification, this would include recipients, subject, and the message body.
*   **Red Arrow:** Click the **`+`** icon to add another action to the block. This allows the rule to perform multiple tasks at once.

## 11. Mobile App

### The Dashboard

The Dashboard is the first screen you see after logging in. It serves as your main hub, providing a quick overview of your upcoming activities and shortcuts to the most important sections of the application.  
<img width="350" height="746" alt="Dashboard Screen" src="https://github.com/user-attachments/assets/aaf4678d-c9a3-4ebb-b679-005ed95e6972" />

- **Blue Arrow (Top):** The **Your Upcoming Events** section lists the events you are scheduled to attend in the near future.
    
- **Blue Arrow (Upper Middle):** The **View Full Calendar** button is a shortcut that navigates you directly to the interactive event calendar.
    
- **Blue Arrow (Lower Middle):** The **Event Definitions** button takes you to the section where you can create and manage reusable event templates.
    
- **Blue Arrow (Bottom):** The **Profile** button navigates to your personal profile page, where you can review your details and competencies.
    
- **Red Arrows:** This is the main **Navigation Bar**. Use these icons to switch between the Dashboard, Calendar, Events list, All Types (Event Definitions), and your Profile.
    

---

### The Calendar

The Calendar provides a visual, monthly overview of all company events. From here, you can navigate through different months and initiate the event scheduling process.  
<img width="350" height="746" alt="Calendar Screen" src="https://github.com/user-attachments/assets/835c2577-18e8-4641-a4cf-c3b238c7b656" />

- **Red Arrows:** The **Create Event Types** button navigates to the Event Definition screen. The **Schedule Event** button opens a form to add a new event to the calendar.
    
- **Purple Arrows:** The **Prev**, **Today**, and **Next** buttons allow you to navigate between different months in the calendar view.
    
- **Green Arrow:** This represents a **Scheduled Event** on the calendar. Tapping on an event will show you its details.
    

---

### Scheduling an Event

This screen appears when you tap "Schedule Event." It allows you to fill in all the necessary details to place a new event on the company calendar, based on a pre-existing Event Type.  
<img width="350" height="746" alt="Schedule Event Form" src="https://github.com/user-attachments/assets/f45c6fec-3302-495f-aa3b-f47d0da65a67" />

- **Blue Arrow (Top):** The **Event Title** field. Enter a specific name for this instance of the event (e.g., "Customer Service - October Session").
    
- **Red Arrows:** The **Event Type** dropdown. Select the predefined event template you want to schedule from this list.
    
- **Purple Arrows:** The **Start/End Date & Time** fields. Use these to set the exact date and time for the event.
    
- **Blue Arrows (Bottom):** The **Room/Location**, **Min Attendees**, and **Max Attendees** fields. Use these to specify logistical details for the event.
    

---

### The Events List

The Events screen provides a comprehensive list of all scheduled events, both past and future. Events are clearly marked with their status, such as "Completed" or "Scheduled."  
<img width="350" height="746" alt="Events List Screen" src="https://github.com/user-attachments/assets/7fa0a883-2f73-4017-aa38-546bc5d7e83f" />

- **Blue Arrows:** Each card represents an individual **Scheduled Event**, showing its title, date, time, and location.
    
- **Red Arrow:** The **View Details** button. Click this to open a pop-up with more in-depth information about that specific event.
    

---

### Event Details

This view provides a complete breakdown of a selected event, including its status, facilitator, precise timings, location, and attendee information.  
<img width="350" height="746" alt="Event Details Modal" src="https://github.com/user-attachments/assets/a47d784c-17ad-48b2-9d7c-06a0ecfc4818" />

- **Blue Arrow:** This pop-up displays all the specific information related to the event you selected, such as the full start and end times, assigned facilitator, location, and attendee counts.
    

---

### The Event Definitions (All Types) Screen

This screen, labeled "All Types," is where you manage Event Definitions. These are reusable templates that standardize events, saving you time when scheduling.  
<img width="350" height="746" alt="Event Definitions Screen" src="https://github.com/user-attachments/assets/b9498cf1-7b05-409f-900a-f3eb7d2b77f7" />

- **Red Arrow:** Click the **Create Event Type** button to open the form for creating a new event template.
    
- **Blue Arrows:** Use the **Search** and **Filter** fields to quickly find specific event definitions from the list.
    
- **Green Arrows:** Each card represents an **Event Definition**, showing its name, a brief description, and its standard duration.
    
- **Purple Arrows:** Click **View Details** to see a summary of the template. Click **Edit** to open the form and make changes to the template.
    

---

### Creating an Event Definition

Use this form to build a new reusable event template. Defining an event here allows you to quickly schedule it later without re-entering the same information.  
<img width="350" height="746" alt="Create Event Definition Form" src="https://github.com/user-attachments/assets/182eda7c-7551-4505-96ee-60593eb2bf3e" />

- **Red Arrows:** Fill in the **Event Name**, **Description**, and default **Facilitator** for this event type.
    
- **Blue Arrows:** Set the standard **Duration** for the event by entering a number and selecting the unit (minutes, hours, or days).
    
- **Purple Arrow:** Click the **Save Definition** button to save the new template to the system.
    

---

### Editing an Event Definition

This screen allows you to modify the details of an existing event template. Any changes made here will apply to future events scheduled using this definition.  
<img width="350" height="746" alt="Edit Event Definition Form" src="https://github.com/user-attachments/assets/01914843-d1c4-4b8f-a0ed-75aa2e751c6f" />

- **Blue Arrows:** The **Event Name**, **Description**, and **Facilitator** fields can be edited here.
    
- **Red Arrows:** The **Duration** of the event template can be adjusted.
    
- **Green Arrows:** Click **Cancel** to discard your changes. Click **Delete** to permanently remove the event definition. Click **Update Definition** to save your changes.
    

---

### Event Definition Details

This view provides a quick summary of an event definition's properties without entering the edit mode.  
<img width="350" height="746" alt="Event Definition Details Modal" src="https://github.com/user-attachments/assets/ab6d826a-ffde-4e72-bef9-ed6452ccf313" />

- **Blue Arrow:** This pop-up displays the key details of the selected event template, including its name, description, facilitator, duration, and creation information.
    

---

### The Employee Competency Profile

The Profile screen is divided into two main sections: Completed Competencies and Required Competencies. This allows employees to track their qualifications and identify any outstanding requirements for their role.

#### Completed Competencies

This tab displays a record of all the training and qualifications the employee has successfully earned.  
<img width="350" height="746" alt="Completed Competencies Profile" src="https://github.com/user-attachments/assets/580c5b91-0f2e-49de-98c6-98a23f2bb3f4" />

- **Blue Arrows:** Each card represents a **Completed Competency**, showing its name, completion date, expiry date (if applicable), and current status (e.g., Valid).
    
- **Red Arrow:** The **Sign Out** button logs the user out of the application.
    

#### Required Competencies

This tab displays a list of competencies that are required for the employee's position but have not yet been completed.  
<img width="350" height="746" alt="Required Competencies Profile" src="https://github.com/user-attachments/assets/c58945b1-23b1-4335-a859-768f52bdb0b3" />

- **Dark Blue Arrow:** Tapping the **Required Competencies** tab switches to this view.
    
- **Blue Arrow:** This area lists any outstanding competencies. In this example, the message indicates the user has no required competencies at the moment.
    
- **Red Arrow:** The **Sign Out** button logs the user out of the application.