# NextHorizon – Career Guidance and Job Recommendation Platform

<p align="center">
  <strong>Empowering students and professionals with AI-driven career guidance and job recommendations.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-Backend-orange" alt="Java">
  <img src="https://img.shields.io/badge/JSP%20%26%20Servlets-Web%20Technology-blue" alt="JSP and Servlets">
  <img src="https://img.shields.io/badge/MySQL-Database-blue" alt="MySQL">
  <img src="https://img.shields.io/badge/Apache%20Tomcat-9-yellow" alt="Apache Tomcat">
  <img src="https://img.shields.io/badge/AI-Google%20Gemini%20%7C%20OpenRouter-purple" alt="AI">
  <img src="https://img.shields.io/badge/Android-WebView-green" alt="Android">
</p>

---

## 1. Project Overview

**NextHorizon** is an AI-powered career guidance and job recommendation platform designed to help students and job seekers make informed career decisions.

Choosing a suitable career can be challenging when individuals are unsure about their interests, abilities, educational options, or the skills required for different professions. NextHorizon addresses this challenge by bringing career assessment, AI-based recommendations, learning resources, profile analysis, job-readiness evaluation, and job opportunities together in one platform.

The platform supports users at different educational stages, including after 10th, 12th, and diploma, as well as individuals exploring career development and employment opportunities.

By combining AI-based analysis with external services, NextHorizon aims to support users throughout their career exploration and development journey.

## 2. Project Objectives

The main objectives of NextHorizon are:

- Help students identify suitable career paths based on their interests, skills, and educational qualifications.
- Generate personalized career recommendations using AI-based analysis.
- Provide career roadmaps and information about the qualifications and skills required for different professions.
- Recommend learning resources to support continuous skill development.
- Analyze resumes, LinkedIn profile information, and public GitHub profiles.
- Evaluate job readiness by comparing user profiles with job requirements.
- Provide relevant job opportunities based on skills, career interests, and location.
- Bring career exploration, learning, and job discovery together in one platform.

## 3. Key Features

### 3.1 Career Assessment

Helps users explore career options based on their educational background and personal preferences.

- Provides assessment paths for students after 10th, 12th, and diploma.
- Evaluates interests, skills, strengths, and career preferences.
- Uses assessment responses to generate personalized career suggestions.
- Helps users understand possible career directions based on their responses.

### 3.2 AI-Based Career Recommendations

Uses AI services to analyze assessment responses and generate personalized career recommendations.

- Suggests career options based on assessment results.
- Provides career match percentages to help users compare recommendations.
- Displays relevant educational qualifications and skills required for different careers.
- Provides short-term, medium-term, and long-term career roadmaps.
- Explains the steps involved in pursuing a selected career.

### 3.3 Learning Resources

Helps users identify learning opportunities and develop skills required for their selected career paths.

- Uses career assessment reports as input.
- Recommends learning materials based on career interests and requirements.
- Suggests courses, books, videos, documentation, notes, and practical projects.
- Helps users identify areas where further learning may be required.

### 3.4 Profile Analysis

Evaluates professional profile information and identifies areas for improvement.

**Resume Analysis**
- Analyzes uploaded resumes.
- Generates an ATS-style score.
- Identifies strengths and missing skills.
- Provides suggestions to improve resume content and relevance to a target role.

**LinkedIn Profile Analysis**
- Analyzes user-provided LinkedIn profile information.
- Suggests improvements to professional profile content.

**GitHub Profile Analysis**
- Uses public GitHub profile information.
- Helps evaluate development activity and project-related information.

### 3.5 Job Readiness Analysis

Helps users understand how well their current profile matches a specific job opportunity.

- Compares the user's resume and skills with a provided job description.
- Identifies matching and missing skills.
- Generates a job-readiness score.
- Highlights areas that require improvement.
- Suggests relevant projects, learning resources, and skills.
- Provides interview preparation questions related to the target role.

### 3.6 Job Recommendations

Helps users discover employment opportunities relevant to their profiles and interests.

- Extracts relevant skills from uploaded resumes.
- Uses the Adzuna Job Search API to retrieve job listings.
- Supports job searches based on location and career field.
- Displays job opportunities matching the user's search criteria and profile.

### 3.7 User Account Management

Provides basic account functionality for registered users.

- Supports user registration and login.
- Uses session-based authentication.
- Provides logout functionality.
- Uses PBKDF2 password hashing to protect stored passwords.

### 3.8 Feedback Management

Allows users to share their experience and suggestions.

- Provides a feedback submission interface.
- Stores submitted feedback in the MySQL database.
- Helps collect suggestions for future improvements.

## 4. Technology Stack

| Component | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Java, JSP, Java Servlets |
| Web Server | Apache Tomcat 9 |
| Database | MySQL |
| Database Connectivity | JDBC |
| AI Integration | Google Gemini, OpenRouter |
| Job Search | Adzuna Job Search API |
| Profile Analysis | GitHub REST API |
| Document Processing | PDF.js, Tesseract.js |
| Android Application | Android Studio, Java, Android WebView |

### Technology Overview

- **HTML, CSS, and JavaScript:** Develop the user interface and interactive frontend components.
- **Java, JSP, and Servlets:** Handle server-side processing, application logic, and user requests.
- **Apache Tomcat:** Hosts and executes the Java web application.
- **MySQL and JDBC:** Store application data and provide database connectivity.
- **Google Gemini and OpenRouter:** Support AI-based analysis and career guidance.
- **Adzuna API:** Provides job-search information.
- **GitHub REST API:** Retrieves public GitHub profile information.
- **PDF.js and Tesseract.js:** Support document and resume processing.
- **Android WebView:** Provides mobile access to the existing web application.

## 5. Application Architecture

NextHorizon follows a **client-server architecture**. The frontend communicates with Java-based backend components, which interact with the database and external services.

### Main Architecture Components

1. **Presentation Layer:** Provides the user interface through HTML, CSS, JavaScript, and JSP pages.
2. **Application Layer:** Java Servlets process incoming requests and manage application functionality.
3. **Database Layer:** MySQL stores user accounts, assessment information, and feedback.
4. **AI Integration Layer:** Connects with Google Gemini and OpenRouter for AI-based analysis and recommendations.
5. **External API Layer:** Integrates with Adzuna and GitHub REST API services.
6. **Android Layer:** Uses Android WebView to access the web application through an Android application.

### Application Workflow

1. The user accesses NextHorizon through a web browser or Android application.
2. The user registers or logs in to access the platform.
3. The user selects a career assessment or another available feature.
4. The frontend sends the required information to the Java backend.
5. Servlets process the request and communicate with the database or external services as required.
6. AI services analyze relevant information and generate recommendations where applicable.
7. The processed results are displayed to the user.

## 6. Database Design

NextHorizon uses **MySQL** as its database management system.

**Database Name:** `careerdb`

The main database tables include:

| Table | Description |
|---|---|
| `users` | Stores registered user account information. |
| `assessments` | Stores career assessment-related information. |
| `feedback` | Stores feedback submitted by users. |

**JDBC** is used to connect the Java backend with MySQL and perform database operations.

## 7. Project Structure

The repository contains the web application, Android application, database scripts, and project documentation.

```text
AICareerGuide/
│
├── Android/                 # Android WebView application
│
├── B46-77/                  # Java web application
│   ├── assessment/          # Career assessment resources
│   ├── database/            # Database-related resources
│   ├── images/              # Application images
│   ├── lib/                 # Application libraries
│   ├── sql/                 # SQL scripts
│   ├── src/                 # Java source files
│   ├── WEB-INF/             # Web configuration and dependencies
│   ├── *.jsp                # JSP pages
│   ├── *.html               # HTML pages
│   ├── *.css                # Stylesheets
│   └── *.js                 # JavaScript files
│
├── screenshots/             # Application screenshots
│
└── README.md                # Project documentation
```

*Note: This is a simplified representation of the main project directories. Additional files and resources are included in the repository.*

## 8. Getting Started

Follow these steps to set up and run the NextHorizon web application locally.

### 8.1 Prerequisites

Install the following software and dependencies:

- JDK 21
- Apache Tomcat 9
- MySQL Server
- MySQL Connector/J
- A Java IDE such as IntelliJ IDEA, Eclipse, or NetBeans
- Android Studio (optional, for the Android application)

### 8.2 Clone the Repository

Open a terminal and execute:

```bash
git clone https://github.com/Srushti-Jadhav2115/AICareerGuide.git
```

Navigate to the project directory:

```bash
cd AICareerGuide
```

### 8.3 Configure the Database

1. Start the MySQL server.
2. Open MySQL Workbench or phpMyAdmin.
3. Create a database named `careerdb`.
4. Execute the relevant SQL scripts provided in the repository.
5. Configure the database connection details in the application.

Ensure that the database name, username, password, and connection settings match your local MySQL configuration.

### 8.4 Configure API Credentials

Some features require external API services. Configure your own credentials for the required services:

- Google Gemini
- OpenRouter
- Adzuna

Use the sample configuration files in the project as a reference wherever applicable.

**Important:** Add actual API credentials only to your local configuration. Never commit API keys, passwords, or private configuration files to a public repository.

### 8.5 Configure MySQL Connector/J

Download MySQL Connector/J and add the required JDBC driver JAR file to the application's `WEB-INF/lib` directory.

This driver allows the Java backend to communicate with the MySQL database.

### 8.6 Compile Java Source Files

Compile the Java source files using JDK 21. Ensure that the generated `.class` files are placed in their appropriate package directories under:

```text
WEB-INF/classes/
```

Verify that the required Java classes and dependencies are available to Tomcat.

### 8.7 Deploy the Application on Tomcat

1. Configure Apache Tomcat 9.
2. Place the web application directory inside Tomcat's `webapps` directory.
3. Ensure that the application files and compiled Java classes are in their correct locations.
4. Start the MySQL server.
5. Start Apache Tomcat.
6. Open the application in a web browser.

### 8.8 Access the Application

Once the server is running, open:

```text
http://localhost:8080/B46-77/index.jsp
```

Make sure both MySQL and Tomcat are running before accessing the application.

## 9. Android Application

NextHorizon also includes an Android application developed using **Android Studio, Java, and WebView**.

The Android application acts as a mobile interface for the existing web platform. It loads the web application through Android WebView rather than implementing a separate Android backend.

### Android Application Details

- Developed using Android Studio and Java.
- Uses Android WebView to display the existing web application.
- Connects to the Java backend hosted on Apache Tomcat.
- Uses the existing MySQL database through the web backend.

### Running the Android Application

The web server and MySQL database must be running and accessible before using the Android application.

**For Android Emulator**

The emulator can access the host computer through:

```text
http://10.0.2.2:8080/B46-77/index.jsp
```

**For a Physical Android Device**

- Connect the phone and computer to the same network.
- Use the computer's reachable local network IP address instead of `10.0.2.2`.
- Ensure that Tomcat is accessible through the network.
- Check firewall settings if the connection is blocked.

## 10. Application Screenshots

The following screenshots demonstrate the main interfaces and features of NextHorizon.

| Application Interface | Preview |
|---|---|
| Career Guidance Interface | ![Career Guidance](screenshots/Screenshot%202026-12-16%20220310.png) |
| Career Assessment | ![Career Assessment](screenshots/Screenshot%202026-12-16%20220357.png) |
| Career Recommendations | ![Career Recommendations](screenshots/Screenshot%202026-12-16%20220411.png) |
| Learning Resources | ![Learning Resources](screenshots/Screenshot%202026-12-16%20220432.png) |
| Profile Analysis | ![Profile Analysis](screenshots/Screenshot%202026-12-16%20220456.png) |
| Job Readiness Analysis | ![Job Readiness](screenshots/Screenshot%202026-12-16%20220514.png) |
| Job Recommendations | ![Job Recommendations](screenshots/Screenshot%202026-12-16%20220529.png) |

## 11. Security and Privacy

NextHorizon incorporates security practices to help protect user information.

- **Password Protection:** Uses PBKDF2 password hashing instead of storing passwords as plain text.
- **Session Management:** Uses session-based authentication to manage logged-in users.
- **API Credential Protection:** Private API credentials and configuration files should remain outside the public repository.
- **Sample Configuration Files:** Sample configuration files help developers configure the application without exposing actual credentials.
- **Personal Information Protection:** Personal details are removed before assessment responses are sent to AI services.

Users should avoid sharing sensitive personal information unnecessarily when using external AI and third-party services.

## 12. Future Enhancements

The following enhancements could extend NextHorizon into a more comprehensive career development platform:

1. **Professional Assessments and Testing Marketplace**  
   Integrate aptitude, reasoning, personality, and career-suitability assessments through partnerships with qualified institutes and assessment providers. This could include free and paid assessments, detailed reports, and professional interpretation.

2. **Institutional Partnerships**  
   Collaborate with schools, colleges, and universities to provide career assessment facilities, institution-level dashboards, and student progress insights.

3. **Professional Career Counselling**  
   Connect students and job seekers with qualified career counsellors through appointment booking and personalized guidance services.

4. **Career Development and Progress Tracking**  
   Introduce personal career goals, skill-development tracking, course and certification progress, and updated career roadmaps based on user development.

5. **Expanded Job and Recruitment Integration**  
   Extend job recommendations with internship opportunities, employer partnerships, improved skill matching, and job application tracking.

These enhancements would help expand the platform's capabilities while supporting users at different stages of their career journeys.

## 13. Contributors

This project was developed collaboratively by:

- **Srushti Jadhav**
- **Snehal Shewale**

Both contributors worked together on the development and implementation of NextHorizon.

---

<p align="center">
  <strong>NextHorizon – Explore Your Potential. Build Your Future.</strong>
</p>
