# Use Cases for Volunteer Sign-Up Management App

## Use Case Title: Login
**Brief Description:**
- This use case describes the process of logging into the system.

**Actors:**
- Volunteer
- Organizer
- Administrator

**Preconditions:**
- The user must be registered in the system.

**Basic Flow:**
1. The user navigates to the login page.
2. The user enters their credentials.
3. The system verifies the credentials.
4. The user gains access to their account.

**Alternate Flows:**
- **Forgot Password**
  - The user selects "Forgot Password."
  - The system sends a password reset link to the user's registered email.

**Exception Flows:**
- **Invalid Credentials**
  - The system displays an error message and prompts the user to re-enter their credentials.
- **System Error**
  - The system displays an error message and logs the issue.

## Use Case Title: Apply for an Event
**Brief Description:**
- This use case describes how a volunteer applies for an event.

**Actors:**
- Volunteer

**Preconditions:**
- The user must be logged in.

**Basic Flow:**
1. The volunteer navigates the event list.
2. The volunteer selects an event to apply for.
3. The system checks eligibility.
4. The application is submitted.
5. The user receives a confirmation message.

**Alternate Flows:**
- If the user is under 18, the system requests guardian information.

**Exception Flows:**
- **System Error**
  - The system displays an error message and logs the issue.

## Use Case Title: Create an Event
**Brief Description:**
- This use case describes how an organizer and administrator create an event.

**Actors:**
- Organizer
- Administrator

**Preconditions:**
- The user must be logged in as an organizer or an administrator.

**Basic Flow:**
1. The organizer or administrator navigates the event creation page.
2. The organizer or administrator fills in event details.
3. The organizer or administrator submits the event.
4. The administrator approves creating an event.
5. The system validates and saves the event.
6. The event is published.

**Alternate Flows:**
- If required documents are missing, the system prompts them.

**Exception Flows:**
- **System Error**
  - The system displays an error message and logs the issue.

## Use Case Title: Approving an Event Application
**Brief Description:**
- This use case describes how an administrator approves event applications.

**Actors:**
- Administrator

**Preconditions:**
- The user must be logged in as an administrator.

**Basic Flow:**
1. The administrator navigates pending event applications.
2. The administrator reviews an application.
3. The administrator approves or rejects the application.
4. The system notifies the applicant of the decision.

**Alternate Flows:**
- If additional information is needed, the system requests it from the applicant.

**Exception Flows:**
- **System Error**
  - The system displays an error message and logs the issue.

## Use Case Title: Manage Events
**Brief Description:**
- This use case describes how an administrator manages events.

**Actors:**
- Administrator

**Preconditions:**
- The user must be logged in as an administrator.

**Basic Flow:**
1. The administrator navigates to the event management page.
2. The administrator views active and pending events.
3. The administrator modifies or deletes an event.
4. The system updates the event details accordingly.

**Alternate Flows:**
- If an event needs urgent cancellation, a notification is sent to relevant users.

**Exception Flows:**
- **System Error**
  - The system displays an error message and logs the issue.

## Use Case Title: View Active Events
**Brief Description:**
- This use case describes how users can view active events.

**Actors:**
- Volunteer
- Organizer
- Administrator

**Basic Flow:**
1. The user navigates the event feed.
2. The system fetches and displays active events.
3. The user browses and selects events for more details.

**Alternate Flows:**
- The system allows filtering based on category or location.

**Exception Flows:**
- **System Error**
  - The system displays an error message and logs the issue.

## Use Case Title: Display Participation Details
**Brief Description:**
- This use case describes how users can view participation details.

**Actors:**
- Volunteer
- Organizer
- Administrator

**Preconditions:**
- The user must be logged in.

**Basic Flow:**
1. The user requests participation details.
2. The system retrieves relevant data.
3. The system displays details.

**Alternate Flows:**
- The user can export participation details.

**Exception Flows:**
- **System Error**
  - The system displays an error message and logs the issue.