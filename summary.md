# Software Documentation: Beit Hanina Community Center Volunteer Management System

---

## 1. Introduction

### Purpose
This web application was developed to enable the Beit Hanina Community Center to efficiently manage volunteers, organizers, and events. It replaces manual spreadsheets and WhatsApp coordination with a modern, integrated digital platform that streamlines operations and saves valuable time.

### Target Audience
- Staff and administrators at the Beit Hanina Community Center.
- Members of the Arab community in East Jerusalem, including school students, university students, and local residents.
- The platform is designed to serve a diverse community, with full support for both Arabic and English.

---

## 2. System Requirements

### Hardware Requirements
- No specific hardware needed. Any desktop, smartphone, laptop, or tablet with internet access is sufficient.

### Software Requirements
- **Server**: Node.js (version 16 or higher), PostgreSQL database.
- **Client**: Any modern web browser (Chrome, Firefox, Edge, Safari).

---

## 3. Installation Instructions

### Website Link
**http://18.192.27.50/**

### Special Notes
- The backend must have a properly configured `.env` file containing database credentials and a JWT secret.
- Ensure database migrations are executed before first use.
- No installation is required for the client. Simply visit the URL in a web browser.

---

## 4. User Instructions

### For Admins / System Maintenance

#### Step-by-Step Usage

**Login:**
- Navigate to the login page and enter your credentials. Admins have full access to maintain the system.

**Dashboard Overview:**
- View all registered users, their assigned roles, total volunteering hours, and all events (active or pending).

**Event Management:**
- Go to the Events section.
- Modify or delete events as necessary.
- Approve or reject events created by organizers.

**Volunteer Management:**
- Navigate to the Volunteers section.
- Review volunteer applications and approve or reject them.
- Track both approved and pending volunteer hours.

**Role & Permission Management:**
- Requires admin manually changing the role in the database.

**Database Rollback**
![Alt text](https://github.com/Community-Center-Vol-App-Dev-Team/Beit-Hanina-Community-Center-Vol-App/blob/main/docs/digrams/aws/1.jpg "AWS lightsail homepage")
- Click on the 3 dots on the top right of the AWS lightsail instance
![Alt text](https://github.com/Community-Center-Vol-App-Dev-Team/Beit-Hanina-Community-Center-Vol-App/blob/main/docs/digrams/aws/2.jpg "AWS lightsail homepage")
- Click on manage to manage the settings of the server
- Click on the snapshots tab
![Alt text](https://github.com/Community-Center-Vol-App-Dev-Team/Beit-Hanina-Community-Center-Vol-App/blob/main/docs/digrams/aws/3.jpg "Snapshots tab")
- Examine which snapshot you want to rollback to and click the 3 dots next to it
![Alt text](https://github.com/Community-Center-Vol-App-Dev-Team/Beit-Hanina-Community-Center-Vol-App/blob/main/docs/digrams/aws/4.jpg "Snapshots tab")
- Click "Create new instance" in the menu
![Alt text](https://github.com/Community-Center-Vol-App-Dev-Team/Beit-Hanina-Community-Center-Vol-App/blob/main/docs/digrams/aws/5.jpg "Snapshots tab")
- **For a new instance: You will be prompted to configure the new instance, including its type, network settings, etc. Once created, you would migrate your application's traffic to this new instance.**

- **For a new disk: You will configure the new disk (e.g., size, type, availability zone). After creation, you would attach this new disk to your existing instance (after detaching the problematic disk) or to a new instance, then mount it.**


### For Other Users

**Organizers:**
- Can log in to create events, manage participant applications, and review volunteer histories for their events.

**Volunteers:**
- Can log in to browse upcoming events, apply to participate, and view their own volunteering history and approved hours.

---

## 5. FAQs & Troubleshooting

**Q: A user is unable to log in.**
A: Ensure the user is registered in the system, approved by an admin, and using the correct email and password.

**Q: Newly created events or updates are not visible.**
A: Refresh the browser, clear the cache, or verify that the event was approved by an admin.

---

## 6. Support

### Contact Information
If the community center requires further support, maintenance, or additional customization, please reach out to the project team:

- Mohammad Abu Khdier
- Jad Jaraisy
- Mohammad Quttaineh
- Mohammad Tbakhy
- Husam Halawani

### Project Repository & Wiki
- **https://github.com/Community-Center-Vol-App-Dev-Team/Beit-Hanina-Community-Center-Vol-App/wiki**

