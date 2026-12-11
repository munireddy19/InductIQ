# InductIQ: Onboarding and Induction Workflow Automation System

A web application that digitises employee onboarding through three role-based portals: Employee, HR and Admin. Built by a team of five as an internship project at the Infosys Mysore campus.

## Features

**Employee portal**
- Complete assigned onboarding tasks and upload required documents
- Track progress, receive notifications and message HR

**HR portal**
- Create tasks with custom text fields, file upload slots and downloadable resources
- Assign tasks, monitor completion and review submissions

**Admin portal**
- View all users, and activate or deactivate accounts

**AI assistant**
- Azure OpenAI GPT-4o chatbot that gives guidance based on the user's role

## Tech stack

| Layer | Technology |
|-------|------------|
| Frontend | Angular 15, TypeScript, HTML, CSS |
| Backend | .NET 8 ASP.NET Core Web API, C# |
| Database | SQL Server LocalDB, Entity Framework Core 8 |
| Security | JWT role-based access control, BCrypt password hashing |
| AI | Azure OpenAI (GPT-4o) |
| Tools | Visual Studio 2022, VS Code, Swagger, Git |

## Architecture

Three tiers: an Angular single-page app calls a REST API, which reads and writes a 16-table SQL Server database.

## How it works

1. An employee registers and signs in. Login first checks the email and role, then the password.
2. HR creates a task and assigns it to all active employees, who receive a notification.
3. The employee fills in the text fields and uploads documents. Status moves from Pending to In Progress to Completed.
4. When all tasks are completed, the employee, HR and Admins are notified.

## Key modules

- **Task management:** the response type (None, Text, File or Both) is worked out from the fields HR adds. HR can require resource files to be downloaded before submission.
- **Notifications:** the app checks for unread notifications every 15 seconds.
- **Messaging:** threaded messages between employees, HR and Admins.
- **AI assistant:** answers within the user's role and declines questions about portals the user cannot access.

## Main API endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | Sign in and receive a JWT |
| POST | `/api/hrtask/tasks` | Create a task |
| POST | `/api/hrtask/assign-all/{id}` | Assign a task to all employees |
| POST | `/api/taskresponse/submit-multi-text` | Submit text responses |
| POST | `/api/taskresponse/submit-slot/{pid}/{sid}` | Upload a document |
| GET | `/api/admin/users` | List users |
| PATCH | `/api/admin/users/{id}/toggle-status` | Activate or deactivate a user |
| POST | `/api/chat` | Chat with the AI assistant |

## Database

| Group | Tables |
|-------|--------|
| Identity | Departments, Employees, Users |
| Tasks | OnboardingTasks, TaskTextFieldDefinitions, TaskUploadSlots, TaskResourceFiles |
| Progress | OnboardingProgress, TaskResponses, TaskSlotResponses |
| Communication and audit | Notifications, Messages, Documents, AuditLogs, ChatLogs, PasswordResetTokens |

## Running locally

These steps need the application source code, which this repository does not yet include.

Requirements: .NET 8 SDK, Node.js 18, SQL Server LocalDB.

1. Create the `InductIQDB` database and set the connection string in the backend settings.
2. Add your own JWT secret and Azure OpenAI settings. Do not commit them.
3. Start the API from Visual Studio (`https://localhost:7012`, Swagger at `/swagger`).
4. In the frontend folder, run `npm install` and then `npx ng serve`, and open `http://localhost:4200`.

## Testing

55 unit test cases and 28 integration test cases, all passing at project closure.

## Development process

Agile Scrum over two sprints: 62 user stories delivered and 30 tracked defects resolved.

## Future scope

Email notifications, Azure cloud deployment, deadline reminders, bulk employee import, document verification, analytics dashboards and a mobile app.
