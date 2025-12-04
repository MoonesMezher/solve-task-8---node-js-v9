# Task Management System API Design

Design a complete backend system for a task management application that helps users organize their daily tasks, projects, and collaborate with team members.

# Analayse:

## System Story:

Goal: A startup wants to build a collaborative task management platform

JWT: Users should be able to create personal accounts and manage their tasks

Users can create projects and invite team members to collaborate

Tasks can be assigned to different team members with due dates

Users should receive notifications for task assignments and deadlines

The system should track task progress and provide basic analytics

## User Stories:

As a new user, I want to create an account so I can start managing my tasks 

As a user, I want to login to access my tasks and projects

=> (signup, login, logout, refresh token, jwt, User model, argon2, cookies)

As a user, I want to create personal tasks with due dates and priorities

=> (Task model, Task to user, Task has priorities)

As a user, I want to organize my tasks into different projects

=> (Project Model, Project has tasks, CRUD)

As a project owner, I want to invite team members to my project

=> (Authorization, JWT, Roles, Each Project has owner, Members)

As a team member, I want to see all tasks assigned to me

=> (Get tasks by user id, require auth middleware)

As a user, I want to update task status (todo, in progress, done)

=> (Task has status (todo, in progress, done), Model)

As a user, I want to set reminders for important tasks

=> (add Reminders to tasks)

As a user, I want to search and filter my tasks

=> (Filter, req.query, req.params, pagination)

As a user, I want to see my task completion statistics

=> (Statistics of task)

# Solve:

## Project Structure:

project-folder/
├── src/
│   ├── controllers/
│   ├── routes/
│   ├── middlewares/
│   ├── models/
│   ├── config/
│   ├── validation/
│   └── utils/
│   └── app.js
├── package.json
├── .env
└── .gitignore

## Required Libraries:

- (
    express, 
    nodmon, 
    morgan, 
    mongoose, 
    jsonwebtoken, 
    dotenv, 
    argon2, 
    express-validator,
    express-rate-limit,
    cors, 
    helmet,
    multer,
    cloudinary,
    nodemailer,
    cookie-parse
)

## Database Models: 

### User Model
{ username, email, password, picture, role, isVerified, lastLogin }

### Project Model
{ title, description, isPublic (Boolean), owner (User), members (User[]), tasks (Task[]), completeAt }

### Task Model
{ title, description, status (Enum), color, dueDate, prioritiy, assignedTo (User), project (Project) }

### Notification Model
{ title, message, sendTo (User), from (User), read (Boolean), readAt }

### Team Model 

### Invite
{ message, from, to, status (Enum) }

### Reminder Model
{ title, task (Task), time, date }

NOTE: (createdAt, updatedAt)

## Middleware:

(RequireAuth, Authorize, Validation, NotFound, Error Handler, RateLimiter, Multer, hasTask, hasProject)

## Authentication:

(JWT, Role Based)

## API Endpoints:

- Auth 
=> Login, Logout, SignUp, Forget Password, Verify Password, Update Password, Refresh Token

- User
=> Profile (require auth), Update Profile, Delete Account

- Task
=> CRUD, Filters (req.query), Update Status, Get my tasks (require auth), Get Statistics
<!-- require auth middleware (cookies, jwt token)
req.user.id
Task.find({ assignedTo: id }) -->

- Project
=> CRUD, Filters (req.query), Add Task, Add members => Delete, (Send Invite (Mail), Accept, Reject, 
Archive)

- Reminder
=> Add Reminder to task

- Notefication
=> Read, Read All, CRUD

## API Analyse:

Request Components (Method, URL, Headers, Body)

Response Componenets (Status Code, Headers, Data)

Predict Errors 

Example: Login
POST (api/v1/auth/login) 
Body: {
    email: string,
    password: string
}

=> 200: { success: true, message: "Logged in Successfully" }
=> 400: { success: false, message "Error Validation" }
=> 500: { success: false, message: "Internal Error" }