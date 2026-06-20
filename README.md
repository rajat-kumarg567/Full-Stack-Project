# AI-Powered Interview & Resume Assistant

## Overview

AI-Powered Interview & Resume Assistant is a full-stack web application designed to help users improve their interview readiness and resume quality through AI-driven analysis. The platform provides secure authentication, resume parsing, skill gap detection, interview report generation, and ATS-optimized resume creation.

---

## Features

### Authentication & Security

* User Registration and Login
* JWT-Based Authentication
* Protected Routes
* Secure Logout with Token Blacklisting
* Cookie-Based Session Management

### AI-Powered Interview Analysis

* Resume Upload and Processing
* Resume Parsing and Skill Extraction
* AI-Generated Interview Reports
* Personalized Feedback and Recommendations
* Skill Gap Detection

### Resume Generation

* ATS-Optimized Resume Creation
* AI-Enhanced Resume Content
* Dynamic PDF Generation using Puppeteer
* Professional Resume Formatting

### Report Management

* Generate Interview Reports
* View Report History
* Recent Reports Dashboard
* Persistent Report Storage

---

## Technology Stack

### Frontend

* React.js
* React Router DOM
* Context API
* Custom Hooks
* Axios
* Vite

### Backend

* Node.js
* Express.js
* JWT Authentication
* Multer
* Cookie Parser

### Database

* MongoDB Atlas
* Mongoose

### AI Integration

* Gemini API

### Validation & Security

* Zod
* JWT
* Token Blacklisting

### PDF Generation

* Puppeteer

---

## System Architecture

```text
Client (React.js)
        |
        v
Service Layer (Axios)
        |
        v
Context API & Custom Hooks
        |
        v
Express.js API
        |
        +------> MongoDB Atlas
        |
        +------> Gemini AI
        |
        +------> Puppeteer PDF Engine
```

---

## Project Structure

```text
project-root
|
├── client
│   ├── src
│   ├── components
│   ├── pages
│   ├── context
│   └── services
|
├── server
│   ├── controllers
│   ├── routes
│   ├── middleware
│   ├── models
│   ├── services
│   └── config
|
└── README.md
```

---

## Installation

### Clone Repository

```bash
git clone <repository-url>
cd project-folder
```

### Install Dependencies

Backend:

```bash
cd server
npm install
```

Frontend:

```bash
cd client
npm install
```

### Environment Variables

Create a `.env` file inside the server directory.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key
```

### Start Backend

```bash
npm run dev
```

### Start Frontend

```bash
npm run dev
```

---

## Workflow

1. User registers or logs in.
2. JWT token is generated and validated.
3. User uploads a resume.
4. Resume data is parsed and processed.
5. Skills are extracted and analyzed.
6. Gemini AI generates interview insights and recommendations.
7. Skill gaps are identified.
8. ATS-optimized resume content is generated.
9. Puppeteer creates a downloadable PDF.
10. Reports are stored and displayed in the dashboard.

---

## Security Features

* JWT Authentication
* Route Protection
* Token Blacklisting
* Secure Logout Mechanism
* Request Validation using Zod
* Cookie-Based Authentication

---

## Future Enhancements

* AI Mock Interviews
* Role-Based Access Control
* Resume Scoring System
* Job Recommendation Engine
* Interview Question Generator
* Analytics Dashboard

---

## Author

Rajat Kumar

B.Tech Software Engineering

GitHub: https://github.com/rajat-kumarg567

---

## License

This project is intended for educational and portfolio purposes.
