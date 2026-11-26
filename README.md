#  CareerMatch – Smart Career Planning & Job Recommendation System

CareerMatch is a career guidance and job recommendation platform designed to help students and job seekers identify suitable career opportunities based on their skills, interests, and qualifications.

The platform provides personalized job recommendations, skill gap analysis, learning roadmaps, and placement readiness evaluations to help users make informed career decisions.

##  Features

- **User Authentication:** Secure registration and login system with separate user and admin roles.
- **Smart Job Recommendations:** Recommends suitable job roles based on user skills and preferences.
- **Skill Management:** Allows users to add and manage their technical skills and proficiency levels.
- **Skill Gap Analysis:** Identifies missing skills required for specific job roles.
- **Personalized Learning Roadmap:** Suggests learning resources to help users improve their skills.
- **Placement Readiness:** Evaluates readiness across technical knowledge, DSA, projects, and interview preparation.
- **Company Comparison:** Compare companies based on job roles, salary ranges, and other available information.
- **Admin Dashboard:** Provides administrative tools and platform analytics.

##  Tech Stack

| Component | Technologies |
|---|---|
| Backend | Java 17 |
| Frontend | React.js, TypeScript |
| Styling | Tailwind CSS |
| Database | SQLite |
| API | REST API |
| Backend Framework | Javalin |
| Database Connectivity | JDBC |
| Build Tool | Maven |
| Frontend Build Tool | Vite |
| Deployment | Docker, Railway |

##  Project Architecture

The project follows a client-server architecture.

```text
             CAREERMATCH
                  |
        +---------+---------+
        |                   |
     Frontend            Backend
        |                   |
   React + Vite         Java 17
        |                   |
        |              REST API
        |                   |
        +------ HTTP -------+
                            |
                       JDBC / SQL
                            |
                       SQLite DB
```

### Backend Structure

The Java backend follows a modular structure:

- `model` – Represents application entities and data models.
- `dao` – Handles database operations using JDBC.
- `service` – Contains application logic, including job matching and skill analysis.
- `util` – Handles database connections and initialization.
- `api` – Manages REST API endpoints.

##  Repository Structure

```text
javaproject/
│
├── CareerMatch_Backend/
│   └── Java Backend Source Code
│
├── CareerMatch_Frontend_Codes/
│   └── Frontend Source Files
│
├── frontend/
│   └── React Frontend Application
│
├── schema.sql
│   └── Database Schema
│
├── Dockerfile
│   └── Container Configuration
│
├── railway.json
│   └── Railway Deployment Configuration
│
├── RAILWAY_DEPLOYMENT_GUIDE.md
│
└── CareerMatch_Project_Report.tex
```

##  Getting Started

### Prerequisites

Make sure you have the following installed:

- Java JDK 17 or higher
- Apache Maven
- Node.js and npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/ganeshsatvik04/javaproject.git
```

```bash
cd javaproject
```

### 2. Run the Backend

Navigate to the backend directory:

```bash
cd CareerMatch_Backend
```

Build the Java project:

```bash
mvn clean package
```

Run the application using the configured Maven build.

### 3. Run the Frontend

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL displayed in your terminal to access the application.

##  Project Objectives

- Simplify career exploration for students and job seekers.
- Connect individual skills with relevant industry opportunities.
- Identify skill gaps and recommend suitable learning resources.
- Help users track their placement preparation.
- Provide a centralized platform for career planning.

##  Future Improvements

- AI-powered career recommendations.
- Resume analysis and automated feedback.
- Integration with real-time job listing platforms.
- Advanced analytics and progress tracking.
- Personalized interview preparation.

##  Contributors

Developed as a collaborative software development project.

##  License

This project is developed for educational purposes.
