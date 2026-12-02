# Trello Board – Scrum Model Based CRM System (Group 03)

**Board:** https://trello.com/b/OWXYiJNR/scrum-model-based-crm-system-group-03  
**Repository:** https://github.com/RIZVI-475120/project-simulator-group-03  
**Course:** Software Engineering · Fall 26-27 · Section P · Group 03

> Scrum board for the Software Engineering project (Fall 26-27, Section P, Group 03). Cards are the user stories from the SRS; each checklist lists the RTM steps for that story.

## Contents
1. Team
2. Board Lists (Workflow)
3. Labels
4. Scrum Process
5. Sprint Plan
6. How Each Sprint Works
7. Definition of Done
8. To-Do (Sprint Backlog)
9. Product Backlog
10. In Progress / Testing / Done

---

## 1. Team

| Member | Trello account | Module | Label |
|---|---|---|---|
| Mahfuz Ahammed Rizvi | rizvi cm | Accounts & Admin | Mahfuz |
| Tanvir Islam Tusar | Tushar Tanvir | Customer Management & Dashboard | Tanvir |
| Tanjibul Arefin | Arefin Nirjhor | Sales & Marketing | Tanjibul |
| Shihab Ahmed | Shihab Ahmed | Support Tickets & Reports | Shihab |

## 2. Board Lists (Workflow)

| List | Meaning |
|---|---|
| Product Backlog | All user stories and NFRs not yet in the current Sprint, in priority order |
| To-Do | Sprint Backlog – the top-priority cards selected for the current Sprint |
| In Progress | Cards the owner is currently working on (feature branch created) |
| Testing / Review | Pull Request opened; teammate reviews against acceptance criteria |
| Done | PR merged into `dev`, all RTM steps ticked |

Flow: **Product Backlog → To-Do → In Progress → Testing / Review → Done**

## 3. Labels

| Label type | Labels |
|---|---|
| Owner | Mahfuz, Tanvir, Tanjibul, Shihab |
| Sprint | Sprint 1, Sprint 2, Sprint 3, Sprint 4, Sprint 5 |
| User role | Customer, Sales Executive, Support Agent, Manager, Admin |
| Type | NFR (non-functional requirement) |

## 4. Scrum Process

| Phase | Weeks | Work |
|---|---|---|
| Pre-game | 1–2 | Product Backlog with priorities and estimates, high-level architecture, design review |
| Development (Sprints 1–5) | 3–12 | Five 2-week Sprints, each delivering a working increment |
| Post-game | 13–14 | Integration, system testing, documentation, final release |

## 5. Sprint Plan

| Sprint | Weeks | Sprint Goal | User Stories | Owners |
|---|---|---|---|---|
| Sprint 1 | 3–4 | Secure login, role-based access, customer management | US-02, US-01, US-22, US-23, US-03, US-08, US-09, US-10, US-07 | Mahfuz, Tanvir |
| Sprint 2 | 5–6 | Lead capture, sales pipeline, follow-up reminders | US-11, US-18, US-12, US-14, US-13 | Tanjibul |
| Sprint 3 | 7–8 | Support tickets: creation, assignment, tracking, feedback | US-04, US-15, US-16, US-05, US-17, US-06 | Shihab, Tanvir |
| Sprint 4 | 9–10 | Customer segmentation and email/SMS campaigns | US-19 | Tanjibul |
| Sprint 5 | 11–12 | Dashboard, reports, activity log, data backup | US-20, US-21, US-24, US-25 | Tanvir, Shihab, Mahfuz |

NFR cards (Security, Reliability & Availability, Performance, Usability) apply to every Sprint and are checked during testing.

## 6. How Each Sprint Works

1. **Sprint Planning (Day 1)** – The team selects the highest-priority cards from the Product Backlog and moves them to **To-Do**. During the Sprint the To-Do list is fixed; new requests go to the Product Backlog.
2. **Development** – The owner moves a card to **In Progress** and creates the branch `feature/US-xx` from `dev`. RTM steps on the checklist are ticked as they are completed. Commits use the card ID, e.g. `feat(US-02): add login and logout`.
3. **Daily Scrum (10–15 min)** – Each member answers: What did I do? What will I do next? Is anything blocking me?
4. **Testing / Review** – The owner pushes the branch and opens a Pull Request into `dev`; the card moves to **Testing / Review**. Another member reviews the PR against the acceptance criteria.
5. **Done** – After approval the PR is merged into `dev`, the feature branch is deleted, and the card moves to **Done**.
6. **Sprint Review (last day)** – The working increment is shown to the instructor (Product Owner/client); feedback is added to the Product Backlog.
7. **Sprint Release** – `CHANGELOG.md` is updated, then `dev` → `stage` → `main`, and a version tag is created (v1.0, v2.0, …). The next Sprint's cards move to To-Do.

## 7. Definition of Done

A card is **Done** only when:
- All RTM steps on its checklist are ticked
- Its acceptance criteria are met
- Its Pull Request is reviewed and merged into `dev`
- Its feature branch is deleted

---

## 8. To-Do (Sprint Backlog – Sprint 1, top 5 priorities)

| # | Card | Owner | Branch |
|---|---|---|---|
| 1 | US-02 · Login and Logout | Mahfuz Ahammed Rizvi | `feature/US-02` |
| 2 | US-01 · Customer Registration | Mahfuz Ahammed Rizvi | `feature/US-01` |
| 3 | US-22 · Create Staff Accounts and Assign Roles | Mahfuz Ahammed Rizvi | `feature/US-22` |
| 4 | US-23 · Deactivate User Account | Mahfuz Ahammed Rizvi | `feature/US-23` |
| 5 | US-03 · Forgot Password | Mahfuz Ahammed Rizvi | `feature/US-03` |

### 1. US-02 · Login and Logout

| Field | Detail |
|---|---|
| Owner | Mahfuz Ahammed Rizvi |
| Sprint | Sprint 1 |
| User role(s) | Customer, Sales Executive, Support Agent, Manager, Admin |
| Git branch | `feature/US-02` |
| User story | As a User (all roles), I want to login with my valid email and password, so that I can use the features of my role. |
| Acceptance criteria | Correct details open the role-based dashboard; wrong details show an error message. |
| RTM reference | Customer 2.0 Login (reused by all users) |

**RTM Steps:**

- [ ] 2.1 Provide a valid email/username
- [ ] 2.2 Provide a valid password
- [ ] 2.3 Click on "Login" button
- [ ] 2.4 Click on "Logout" to end the session

### 2. US-01 · Customer Registration

| Field | Detail |
|---|---|
| Owner | Mahfuz Ahammed Rizvi |
| Sprint | Sprint 1 |
| User role(s) | Customer |
| Git branch | `feature/US-01` |
| User story | As a Customer, I want to register an account with my name, email, phone number, and password, so that I can use the customer portal. |
| Acceptance criteria | Account is created and a verification link is sent to the registered email. |
| RTM reference | Customer 1.0 Registration |

**RTM Steps:**

- [ ] 1.1 Take the full name from the customer
- [ ] 1.2 Take a valid email address
- [ ] 1.3 Take a valid phone number
- [ ] 1.4 Take a valid password
- [ ] 1.5 Confirm the password
- [ ] 1.6 Click on "Register" button
- [ ] 1.7 Verify the account through the email link

### 3. US-22 · Create Staff Accounts and Assign Roles

| Field | Detail |
|---|---|
| Owner | Mahfuz Ahammed Rizvi |
| Sprint | Sprint 1 |
| User role(s) | Admin |
| Git branch | `feature/US-22` |
| User story | As an Admin, I want to create staff accounts and assign roles, so that each user can only use the right features. |
| Acceptance criteria | New user can login and sees only the menus of the assigned role. |
| RTM reference | Admin 3.0 User Management (3.1 to 3.4) |

**RTM Steps:**

- [ ] 3.1 Click on "Add User" button
- [ ] 3.2 Enter the staff name, email, and password
- [ ] 3.3 Assign a role to the user
- [ ] 3.4 Click on "Create User" button

### 4. US-23 · Deactivate User Account

| Field | Detail |
|---|---|
| Owner | Mahfuz Ahammed Rizvi |
| Sprint | Sprint 1 |
| User role(s) | Admin |
| Git branch | `feature/US-23` |
| User story | As an Admin, I want to deactivate a user account, so that former employees cannot access customer data. |
| Acceptance criteria | Deactivated user cannot login to the system. |
| RTM reference | Admin 3.0 User Management (3.5 to 3.6) |

**RTM Steps:**

- [ ] 3.5 Edit the user details
- [ ] 3.6 Deactivate a user account

### 5. US-03 · Forgot Password

| Field | Detail |
|---|---|
| Owner | Mahfuz Ahammed Rizvi |
| Sprint | Sprint 1 |
| User role(s) | Customer, Sales Executive, Support Agent, Manager, Admin |
| Git branch | `feature/US-03` |
| User story | As a User (all roles), I want to reset my password using my registered email, so that I can get back into my account if I forget the password. |
| Acceptance criteria | Reset link is sent to the email and the new password works for login. |
| RTM reference | Customer 3.0 Forgot Password (reused by all users) |

**RTM Steps:**

- [ ] 3.1 Click on "Forgot Password"
- [ ] 3.2 Enter the registered email address
- [ ] 3.3 Open the reset link from the email
- [ ] 3.4 Set and confirm a new password

---

## 9. Product Backlog (priority order)

| # | Card | Owner | Sprint |
|---|---|---|---|
| 1 | US-08 · Add Customer | Tanvir Islam Tusar | Sprint 1 |
| 2 | US-09 · Search and Update Customer | Tanvir Islam Tusar | Sprint 1 |
| 3 | US-10 · Record Interaction | Tanvir Islam Tusar | Sprint 1 |
| 4 | US-07 · Profile Management | Tanvir Islam Tusar | Sprint 1 |
| 5 | NFR · Security | Mahfuz Ahammed Rizvi | NFR |
| 6 | NFR · Reliability & Availability | Shihab Ahmed | NFR |
| 7 | US-11 · Add Lead | Tanjibul Arefin | Sprint 2 |
| 8 | US-18 · Assign Work | Tanjibul Arefin | Sprint 2 |
| 9 | US-12 · Sales Pipeline | Tanjibul Arefin | Sprint 2 |
| 10 | US-14 · Convert Lead | Tanjibul Arefin | Sprint 2 |
| 11 | US-13 · Follow-up Reminder | Tanjibul Arefin | Sprint 2 |
| 12 | US-04 · Submit Support Ticket | Shihab Ahmed | Sprint 3 |
| 13 | US-15 · View Assigned Tickets | Shihab Ahmed | Sprint 3 |
| 14 | US-16 · Handle Ticket | Shihab Ahmed | Sprint 3 |
| 15 | US-05 · Track Ticket | Shihab Ahmed | Sprint 3 |
| 16 | US-17 · View Customer History | Tanvir Islam Tusar | Sprint 3 |
| 17 | US-06 · Service Feedback | Shihab Ahmed | Sprint 3 |
| 18 | US-19 · Marketing Campaign | Tanjibul Arefin | Sprint 4 |
| 19 | US-20 · Dashboard | Tanvir Islam Tusar | Sprint 5 |
| 20 | US-21 · Reports | Shihab Ahmed | Sprint 5 |
| 21 | US-24 · Activity Log | Mahfuz Ahammed Rizvi | Sprint 5 |
| 22 | US-25 · Data Backup | Mahfuz Ahammed Rizvi | Sprint 5 |
| 23 | NFR · Performance | Tanjibul Arefin | NFR |
| 24 | NFR · Usability | Tanvir Islam Tusar | NFR |

### Sprint 1 (remaining)

#### US-08 · Add Customer

| Field | Detail |
|---|---|
| Owner | Tanvir Islam Tusar |
| Sprint | Sprint 1 |
| User role(s) | Sales Executive |
| Git branch | `feature/US-08` |
| User story | As a Sales Executive, I want to add a new customer with contact and company details, so that all customer information is stored in one place. |
| Acceptance criteria | Customer record is saved and appears in the customer list. |
| RTM reference | Sales Executive 3.0 Add Customer |

**RTM Steps:**

- [ ] 3.1 Enter the customer name
- [ ] 3.2 Enter the company name
- [ ] 3.3 Enter the email and phone number
- [ ] 3.4 Enter the address
- [ ] 3.5 Click on "Save Customer" button

#### US-09 · Search and Update Customer

| Field | Detail |
|---|---|
| Owner | Tanvir Islam Tusar |
| Sprint | Sprint 1 |
| User role(s) | Sales Executive |
| Git branch | `feature/US-09` |
| User story | As a Sales Executive, I want to search and update customers by name, phone, or company, so that I can find and correct a customer record quickly. |
| Acceptance criteria | Matching records are shown within 2 seconds and changes are saved. |
| RTM reference | Sales Executive 4.0 Search and Update Customer |

**RTM Steps:**

- [ ] 4.1 Enter name, phone, or company in the search box
- [ ] 4.2 Filter customers by tag or status
- [ ] 4.3 Open the customer profile
- [ ] 4.4 Edit the details and click on "Update" button

#### US-10 · Record Interaction

| Field | Detail |
|---|---|
| Owner | Tanvir Islam Tusar |
| Sprint | Sprint 1 |
| User role(s) | Sales Executive |
| Git branch | `feature/US-10` |
| User story | As a Sales Executive, I want to record calls, emails, and meetings with a customer, so that the full interaction history is available to the team. |
| Acceptance criteria | Interaction appears in the customer history with date and time. |
| RTM reference | Sales Executive 5.0 Record Interaction |

**RTM Steps:**

- [ ] 5.1 Select the customer
- [ ] 5.2 Select the interaction type (call, email, or meeting)
- [ ] 5.3 Write the notes
- [ ] 5.4 Click on "Save Interaction" button

#### US-07 · Profile Management

| Field | Detail |
|---|---|
| Owner | Tanvir Islam Tusar |
| Sprint | Sprint 1 |
| User role(s) | Customer |
| Git branch | `feature/US-07` |
| User story | As a Customer, I want to update my profile and contact information, so that the company always has my correct details. |
| Acceptance criteria | Updated details are saved and shown on the profile page. |
| RTM reference | Customer 4.0 Profile Management |

**RTM Steps:**

- [ ] 4.1 View the profile information
- [ ] 4.2 Edit name, phone number, and address
- [ ] 4.3 Click on "Save Changes" button

### Sprint 2

#### US-11 · Add Lead

| Field | Detail |
|---|---|
| Owner | Tanjibul Arefin |
| Sprint | Sprint 2 |
| User role(s) | Sales Executive |
| Git branch | `feature/US-11` |
| User story | As a Sales Executive, I want to add new leads with their source, so that no sales opportunity is missed. |
| Acceptance criteria | Lead is saved with status "New" in the lead list. |
| RTM reference | Sales Executive 6.0 Lead Management (6.1 to 6.4) |

**RTM Steps:**

- [ ] 6.1 Click on "Add Lead" button
- [ ] 6.2 Enter the lead name and contact details
- [ ] 6.3 Select the lead source
- [ ] 6.4 Save the lead with status "New"

#### US-18 · Assign Work

| Field | Detail |
|---|---|
| Owner | Tanjibul Arefin |
| Sprint | Sprint 2 |
| User role(s) | Manager |
| Git branch | `feature/US-18` |
| User story | As a Manager, I want to assign leads and tickets to team members, so that work is shared fairly in the team. |
| Acceptance criteria | The assigned member receives the item with a notification. |
| RTM reference | Manager 4.0 Assign Work |

**RTM Steps:**

- [ ] 4.1 Select a lead or ticket
- [ ] 4.2 Select a team member
- [ ] 4.3 Click on "Assign" button

#### US-12 · Sales Pipeline

| Field | Detail |
|---|---|
| Owner | Tanjibul Arefin |
| Sprint | Sprint 2 |
| User role(s) | Sales Executive |
| Git branch | `feature/US-12` |
| User story | As a Sales Executive, I want to move a deal through the pipeline stages, so that I can track the progress of each sale. |
| Acceptance criteria | Deal shows its updated stage on the pipeline board. |
| RTM reference | Sales Executive 7.0 Sales Pipeline |

**RTM Steps:**

- [ ] 7.1 View the pipeline board
- [ ] 7.2 Enter the expected deal value
- [ ] 7.3 Move the deal to the next stage
- [ ] 7.4 Mark the deal as Won or Lost

#### US-14 · Convert Lead

| Field | Detail |
|---|---|
| Owner | Tanjibul Arefin |
| Sprint | Sprint 2 |
| User role(s) | Sales Executive |
| Git branch | `feature/US-14` |
| User story | As a Sales Executive, I want to convert a won lead into a customer, so that the new customer is managed in the CRM. |
| Acceptance criteria | Lead status changes to "Won" and a customer profile is created. |
| RTM reference | Sales Executive 6.0 Lead Management (6.5) |

**RTM Steps:**

- [ ] 6.5 Convert a won lead into a customer

#### US-13 · Follow-up Reminder

| Field | Detail |
|---|---|
| Owner | Tanjibul Arefin |
| Sprint | Sprint 2 |
| User role(s) | Sales Executive |
| Git branch | `feature/US-13` |
| User story | As a Sales Executive, I want to set follow-up reminders for leads, so that I do not forget to contact a customer. |
| Acceptance criteria | Reminder notification appears on the due date and time. |
| RTM reference | Sales Executive 8.0 Follow-up Reminder |

**RTM Steps:**

- [ ] 8.1 Select a lead or customer
- [ ] 8.2 Set the reminder date and time
- [ ] 8.3 Add a reminder note
- [ ] 8.4 Receive the reminder notification

### Sprint 3

#### US-04 · Submit Support Ticket

| Field | Detail |
|---|---|
| Owner | Shihab Ahmed |
| Sprint | Sprint 3 |
| User role(s) | Customer |
| Git branch | `feature/US-04` |
| User story | As a Customer, I want to submit a support ticket with the details of my problem, so that the company can solve it. |
| Acceptance criteria | The ticket is saved, and a unique ticket ID is shown and emailed. |
| RTM reference | Customer 5.0 Submit Support Ticket |

**RTM Steps:**

- [ ] 5.1 Select the issue category
- [ ] 5.2 Enter the ticket subject
- [ ] 5.3 Describe the problem
- [ ] 5.4 Optionally attach a file or screenshot
- [ ] 5.5 Submit the ticket
- [ ] 5.6 Show the ticket ID

#### US-15 · View Assigned Tickets

| Field | Detail |
|---|---|
| Owner | Shihab Ahmed |
| Sprint | Sprint 3 |
| User role(s) | Support Agent |
| Git branch | `feature/US-15` |
| User story | As a Support Agent, I want to view the tickets assigned to me, so that I can work on them by priority. |
| Acceptance criteria | Assigned tickets are listed and sorted by priority and date. |
| RTM reference | Support Agent 3.0 View Assigned Tickets |

**RTM Steps:**

- [ ] 3.1 Open the My Tickets page
- [ ] 3.2 Sort tickets by priority and date
- [ ] 3.3 Filter tickets by status

#### US-16 · Handle Ticket

| Field | Detail |
|---|---|
| Owner | Shihab Ahmed |
| Sprint | Sprint 3 |
| User role(s) | Support Agent |
| Git branch | `feature/US-16` |
| User story | As a Support Agent, I want to reply to a ticket and update its status, so that the customer is informed about the solution. |
| Acceptance criteria | The reply is sent to the customer and the new status is saved. |
| RTM reference | Support Agent 4.0 Handle Ticket |

**RTM Steps:**

- [ ] 4.1 Open a ticket
- [ ] 4.2 Set the ticket priority
- [ ] 4.3 Write a reply to the customer
- [ ] 4.4 Change the status to In Progress, Resolved, or Closed
- [ ] 4.5 Update the ticket

#### US-05 · Track Ticket

| Field | Detail |
|---|---|
| Owner | Shihab Ahmed |
| Sprint | Sprint 3 |
| User role(s) | Customer |
| Git branch | `feature/US-05` |
| User story | As a Customer, I want to track the status of my tickets and reply to the agent, so that I know the progress of my problem. |
| Acceptance criteria | The ticket list shows the current status and full conversation. |
| RTM reference | Customer 6.0 Track Ticket |

**RTM Steps:**

- [ ] 6.1 View the list of my tickets
- [ ] 6.2 Open a ticket to see its status
- [ ] 6.3 Reply to the support agent

#### US-17 · View Customer History

| Field | Detail |
|---|---|
| Owner | Tanvir Islam Tusar |
| Sprint | Sprint 3 |
| User role(s) | Support Agent |
| Git branch | `feature/US-17` |
| User story | As a Support Agent, I want to view a customer's past tickets and interactions, so that I can understand the problem quickly. |
| Acceptance criteria | Customer history opens from the ticket page. |
| RTM reference | Support Agent 5.0 View Customer History |

**RTM Steps:**

- [ ] 5.1 Open the customer profile from the ticket
- [ ] 5.2 View past tickets and interactions

#### US-06 · Service Feedback

| Field | Detail |
|---|---|
| Owner | Shihab Ahmed |
| Sprint | Sprint 3 |
| User role(s) | Customer |
| Git branch | `feature/US-06` |
| User story | As a Customer, I want to rate the service after my ticket is closed, so that the company can improve its service. |
| Acceptance criteria | A rating from 1 to 5 and a comment are saved against the ticket. |
| RTM reference | Customer 7.0 Service Feedback |

**RTM Steps:**

- [ ] 7.1 Select a closed ticket
- [ ] 7.2 Give a rating from 1 to 5
- [ ] 7.3 Write a comment
- [ ] 7.4 Submit feedback

### Sprint 4

#### US-19 · Marketing Campaign

| Field | Detail |
|---|---|
| Owner | Tanjibul Arefin |
| Sprint | Sprint 4 |
| User role(s) | Manager |
| Git branch | `feature/US-19` |
| User story | As a Manager, I want to create customer segments and send email or SMS campaigns, so that I can promote offers to the right customers. |
| Acceptance criteria | Campaign is sent to the selected segment and the delivery count is shown. |
| RTM reference | Manager 5.0 Marketing Campaign |

**RTM Steps:**

- [ ] 5.1 Create a customer segment using filters
- [ ] 5.2 Select the campaign type (email or SMS)
- [ ] 5.3 Write the campaign message
- [ ] 5.4 Set the sending date and time
- [ ] 5.5 Click on "Send Campaign" button
- [ ] 5.6 View the delivery and response count

### Sprint 5

#### US-20 · Dashboard

| Field | Detail |
|---|---|
| Owner | Tanvir Islam Tusar |
| Sprint | Sprint 5 |
| User role(s) | Manager |
| Git branch | `feature/US-20` |
| User story | As a Manager, I want to view the sales and support dashboard, so that I can monitor the performance of the team. |
| Acceptance criteria | Dashboard shows charts of sales, deals, and ticket statistics. |
| RTM reference | Manager 6.0 Dashboard |

**RTM Steps:**

- [ ] 6.1 View the sales chart
- [ ] 6.2 View the deal pipeline summary
- [ ] 6.3 View the ticket statistics

#### US-21 · Reports

| Field | Detail |
|---|---|
| Owner | Shihab Ahmed |
| Sprint | Sprint 5 |
| User role(s) | Manager |
| Git branch | `feature/US-21` |
| User story | As a Manager, I want to generate and export reports for a date range, so that I can share results with higher management. |
| Acceptance criteria | The report is generated and downloaded as PDF or Excel. |
| RTM reference | Manager 7.0 Reports |

**RTM Steps:**

- [ ] 7.1 Select the report type
- [ ] 7.2 Select the date range
- [ ] 7.3 Generate the report
- [ ] 7.4 Export as PDF or Excel

#### US-24 · Activity Log

| Field | Detail |
|---|---|
| Owner | Mahfuz Ahammed Rizvi |
| Sprint | Sprint 5 |
| User role(s) | Admin |
| Git branch | `feature/US-24` |
| User story | As an Admin, I want to view the activity log of all users, so that I can monitor actions and detect misuse. |
| Acceptance criteria | Log shows the user, action, date, and time, and can be filtered. |
| RTM reference | Admin 4.0 Activity Log |

**RTM Steps:**

- [ ] 4.1 Open the activity log
- [ ] 4.2 Filter the log by user and date

#### US-25 · Data Backup

| Field | Detail |
|---|---|
| Owner | Mahfuz Ahammed Rizvi |
| Sprint | Sprint 5 |
| User role(s) | Admin |
| Git branch | `feature/US-25` |
| User story | As an Admin, I want to take a backup of the CRM database, so that data can be restored after any failure. |
| Acceptance criteria | Backup file is created and listed with its date and time. |
| RTM reference | Admin 5.0 Data Backup |

**RTM Steps:**

- [ ] 5.1 Click on "Backup Now" button
- [ ] 5.2 Download the backup file

### Non-Functional Requirements

#### NFR · Security

| Field | Detail |
|---|---|
| Owner | Mahfuz Ahammed Rizvi |
| Type | Non-functional requirement (applies to every Sprint) |
| RTM reference | SRS 1.3.2 · 2.0 Security |

**RTM Steps:**

- [ ] 2.1 Passwords must be stored in encrypted (hashed) form.
- [ ] 2.2 Each user must only access the features allowed by his or her role.
- [ ] 2.3 A user session should log out automatically after 15 minutes of inactivity.
- [ ] 2.4 All data must be transferred over a secure HTTPS connection.

#### NFR · Reliability & Availability

| Field | Detail |
|---|---|
| Owner | Shihab Ahmed |
| Type | Non-functional requirement (applies to every Sprint) |
| RTM reference | SRS 1.3.2 · 4.0 Reliability and Availability |

**RTM Steps:**

- [ ] 4.1 Verify system availability against the 99% requirement
- [ ] 4.2 Verify automatic daily database backup
- [ ] 4.3 Check recovery from an interrupted transaction without data loss

#### NFR · Performance

| Field | Detail |
|---|---|
| Owner | Tanjibul Arefin |
| Type | Non-functional requirement (applies to every Sprint) |
| RTM reference | SRS 1.3.2 · 3.0 Performance |

**RTM Steps:**

- [ ] 3.1 Each page should load within 3 seconds under normal load.
- [ ] 3.2 Customer search results should be shown within 2 seconds.
- [ ] 3.3 The system should support at least 200 users working at the same time.

#### NFR · Usability

| Field | Detail |
|---|---|
| Owner | Tanvir Islam Tusar |
| Type | Non-functional requirement (applies to every Sprint) |
| RTM reference | SRS 1.3.2 · 1.0 Usability |

**RTM Steps:**

- [ ] 1.1 All menus and options should be easy to navigate, with clear labels and a consistent design on every page.
- [ ] 1.2 A new user should be able to do basic tasks, such as adding a customer or submitting a ticket, without any training.
- [ ] 1.3 The system should work on both desktop and mobile browsers with a responsive layout.

---

## 10. In Progress / Testing / Done

| List | Cards |
|---|---|
| In Progress | (none yet) |
| Testing / Review | (none yet) |
| Done | (none yet) |

*Snapshot of the Trello board taken on 2026-12-02.*
