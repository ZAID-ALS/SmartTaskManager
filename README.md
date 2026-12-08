v# Smart Task Manager

A full-stack task management application developed
as part of my Media Informatics studies at BHT Berlin.

## Features

- Create and display tasks
- Mark tasks as completed
- Soft-delete tasks
- Sort by priority and due date
- Loading, success and error states
- Frontend and backend communication via REST API

## Tech Stack

| Frontend | Backend | Tools |
|---|---|---|
| Next.js | Java 21 | Git & GitHub |
| React | Spring Boot | Maven |
| TypeScript | REST API | npm |
| CSS | JUnit & MockMvc | Google Stitch |

## Architecture

Next.js Frontend
       |
   HTTP / JSON
       |
Spring Boot REST API
       |
In-Memory Task Storage

## Screenshots

![Dashboard](docs/screenshots/stitch-dashboard-final.png)

![Create Task](docs/screenshots/stitch-create-task-final.png)

*UI prototypes created with Google Stitch.*

## Getting Started

### Backend

```bash
mvn -f backend/pom.xml spring-boot:run
```

### Frontend

```bash
npm --prefix frontend install
npm --prefix frontend run dev
```

Open http://localhost:3000 in your browser.

## Testing

```bash
mvn -f backend/pom.xml test
```

## Project Scope

This academic project explores full-stack development,
REST APIs, software architecture, testing and
AI-assisted development using Codex and Cursor.

Task data is stored in memory without a database.

## Author

Zaid Alsalamah
Media Informatics Student | BHT Berlin

[LinkedIn](https://www.linkedin.com/in/zaid-alsalamah-675644246/
