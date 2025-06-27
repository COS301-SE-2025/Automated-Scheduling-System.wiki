# DISCON Specialists - User Manual

Welcome to the user manual for the DISCON Specialists Automated Scheduling System. This guide will walk you through the main features and functionalities of the platform.

## Table of Contents
1.  [General Interface Elements](#general-interface-elements)
2.  [Landing Page](#1-landing-page)
3.  [Authentication (Login & Sign Up)](#2-authentication-login--sign-up)
4.  [Dashboard](#3-dashboard)
5.  [User Management](#4-user-management)
    - [Users List](#users-list)
    - [Add/Edit User Form](#addedit-user-form)
6.  [Calendar](#5-calendar)
    - [Calendar Views](#calendar-views)
    - [Add New Event Form](#add-new-event-form)
    - [Event Details](#event-details)
7.  [Events Page](#6-events-page)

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

The calendar provides a visual representation of all events. You can view it by day, week, or month.

### Calendar Views

![Calendar-month](https://github.com/user-attachments/assets/58172ae4-ec45-4166-9721-70e55aea4f3c)
![Calendar-week](https://github.com/user-attachments/assets/7514ccb3-b50a-457b-ab82-7d2b0443b78e)
![Calendar-day](https://github.com/user-attachments/assets/732d8aa8-8412-485a-9f17-e1c5d65fd23b)

*   **Pink Arrow:** The **Add Event** button opens the "Add New Event" form.
*   **Blue Arrows:** The **navigation arrows** (`<` and `>`) allow you to move to the previous or next day, week, or month, depending on the current view.
*   **Green Arrows:** The **view toggles** (**month**, **week**, **day**) allow you to switch between the different calendar layouts.
*   **Black Arrows:** Point to existing **events** on the calendar. Clicking an event opens the "Event Details" modal.
*   **Pink Outlined Box:** This highlights an **empty time slot**. You can click (or drag for **week**/**day** layout) on any empty space to quickly create a new event pre-filled for that time.

### Add New Event Form

This form appears when you click the "Add Event" button or an empty time slot.

![Calendar add event](https://github.com/user-attachments/assets/b1b666d1-c291-41e2-b5c2-d3a6a1e6d8d2)

*   **Red Arrows:** These point to the various fields for creating an event:
    *   **Event Title:** The name of the event.
    *   **Event Type:** A category for the event (e.g., Meeting, Report).
    *   **Relevant Parties:** The group or individuals involved.
    *   **Date:** A date picker for the event.
    *   **All-day event:** A checkbox to mark the event as lasting the entire day.
    *   **Start Time / End Time:** Time pickers for the event's duration.
*   **Black Arrow:** The **Cancel** button closes the form without creating the event.
*   **Green Arrow:** The **Save Event** button creates the event and adds it to the calendar.

### Event Details

Clicking on an existing event in the calendar will display its details in a pop-up modal.

![Event details](https://github.com/user-attachments/assets/e07ec739-5eed-42b4-8118-e651a36bd71a)

*   **Black Arrow:** The **Edit** button opens the event creation form with the existing details pre-filled, allowing you to make changes.
*   **Red Arrow:** The **Delete** button will permanently remove the event from the calendar (a confirmation is usually required).
*   **Close Button:** Closes the modal and returns you to the calendar view.

---
## 6. Events Page

The Events page displays all company events in a card-based list format, providing a different way to view and manage scheduled activities.

![Events page](https://github.com/user-attachments/assets/3007c651-e6b9-4bf0-8b18-6240cc4cce94)

*   **Pink Arrow:** The **Add Event** button opens the "Add New Event" form.
*   **Black Arrows:** These point to the individual **event cards**, each summarizing an event with its date, time, title, and type.
*   **Green Arrow:** The **Edit icon** on an event card allows you to modify the details of that event.
*   **Red Arrow:** The **Delete icon** on an event card allows you to remove that event from the system.