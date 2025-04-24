# Architecture and Design

## System Overview
The Beit-Hanina-Community-Center-Vol-App is built using a three-layer architecture: User Interface, Backend Logic, and Database. It supports three user roles—Volunteers, Organizers, and Admins—each with distinct capabilities and access levels.

The User Interface offers language switching (Arabic/English), theme toggling (light/dark), and info access on all screens. It allows users to log in, manage profiles, and interact with volunteering events based on their role.

The Backend handles all business logic, including authentication, role management, event creation, and approval workflows. Only Admins have the authority to approve or reject users and events.

The Database stores user data, events, volunteering history, and preferences. Data access is managed securely through the backend, maintaining a clean separation of concerns for easier maintenance and scalability.

## System Components

### Application Layer
The Application layer is developed using React, JavaScript, HTML, and CSS, providing responsive and multilingual interfaces for three user roles:

#### Volunteer Interface
- **Profile Module**: Displays personal information, approved/unapproved hours, and export to PDF.  
- **Volunteering Opportunities Module**: Allows filtering and browsing available events.  
- **Account Settings Module**: Change password, sign out.

#### Organizer Interface
- **Event Creation Module**: Create events with title, time, required skills, and description.
- **Volunteer Approval Module**: Approve or reject volunteer applications for events.  
- **Volunteer History Module**: View previous participants and their hours.

#### Admin Interface
- **Approval Dashboard**: Approve or reject volunteers and organizer-submitted events.  
- **System Overview Panel**: Monitor all events, users, and activity across the platform.


### Backend Layer
The Backend manages authentication, business logic, and data exchange. It includes modules for role-based login (Volunteer, Organizer, Admin), password security, and session control.

- The **Event Management Module** handles event creation and status tracking (pending, approved, rejected).  
- The **Approval Workflow** allows Admins to approve or reject users and events.  
- The **User Profile Module** updates personal info, tracks volunteering hours, and exports them to PDF.  
- Communication with the frontend is done via JSON over HTTP, ensuring secure and efficient data flow.

### Database Layer
The Database Layer uses PostgreSQL to store users, events, volunteering hours, and preferences. It ensures data integrity, supports real-time updates, and keeps user roles, approvals, and settings consistent across the system.

## DataFlow
Users interact with the application, which sends API calls to the backend. The backend processes these calls and interacts with the database as needed. The result is sent back as JSON data for rendering on the frontend. All user actions, from volunteering to admin approvals, are stored and synchronized with the database.


## Database Design
![DataFlow diagram for registering](https://github.com/Community-Center-Vol-App-Dev-Team/Beit-Hanina-Community-Center-Vol-App/blob/main/docs/digrams/database-digram.png)


## DataFlow Diagram
![DataFlow diagram for registering](https://github.com/Community-Center-Vol-App-Dev-Team/Beit-Hanina-Community-Center-Vol-App/blob/main/docs/digrams/dataFlow.png)

## Sequence diagram for registering a new volunteer:
![Sequence diagram for registering](https://github.com/Community-Center-Vol-App-Dev-Team/Beit-Hanina-Community-Center-Vol-App/blob/main/docs/digrams/h3/user_auth_sequence.png)
