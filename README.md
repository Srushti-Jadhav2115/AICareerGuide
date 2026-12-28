 <div align="center">

# NextHorizon

### Career Guidance and Job Recommendation Platform

**An integrated platform for career exploration, skill development, profile evaluation, and job discovery.**

<p>
<img src="https://img.shields.io/badge/Java-21-orange?logo=openjdk" />
<img src="https://img.shields.io/badge/Frontend-HTML%20%7C%20CSS%20%7C%20JavaScript-blue" />
<img src="https://img.shields.io/badge/Backend-JSP%20%7C%20Servlets-green" />
<img src="https://img.shields.io/badge/Database-MySQL-blue?logo=mysql" />
<img src="https://img.shields.io/badge/Platform-Web%20%7C%20Android-purple" />
</p>

</div>

---

## 1. Overview

NextHorizon is a web-based career guidance and job recommendation platform designed to help students and job seekers make informed career decisions and prepare for employment opportunities.

Choosing a suitable career requires an understanding of individual interests, academic qualifications, skills, and professional opportunities. Similarly, preparing for employment involves identifying skill gaps, improving professional profiles, and understanding industry requirements.

NextHorizon brings these activities together through a single application that combines career assessment, AI-assisted recommendations, learning resources, resume and profile analysis, job readiness evaluation, and job discovery.

The platform supports different educational pathways, including after 10th, 12th, and diploma, while also providing career preparation tools for individuals exploring employment opportunities.

By connecting career exploration with practical skill development and job preparation, NextHorizon aims to provide a structured approach to career planning and professional growth.

## 2. Objectives

- Provide career guidance based on educational background, interests, strengths, and skills.
- Help students explore suitable academic and professional career pathways.
- Generate AI-assisted career recommendations and personalized development roadmaps.
- Suggest relevant learning resources for acquiring career-specific skills.
- Analyse resumes and professional profiles to identify strengths and improvement areas.
- Evaluate job readiness by comparing user profiles against specific job descriptions.
- Identify skill gaps and recommend suitable learning activities and projects.
- Retrieve relevant employment opportunities through external job search services.
- Provide a common platform for career exploration, professional development, and job discovery.

## 3. Key Features

### 3.1 Career Assessment

Provides an adaptive assessment experience based on the user's educational background.

- Supports students after 10th, 12th, and diploma education.
- Considers academic streams, interests, strengths, skills, and career preferences.
- Processes assessment responses to identify suitable career directions.
- Generates personalized career recommendations based on the collected information.

### 3.2 AI-Based Career Recommendations

Uses AI integrations to analyse assessment information and generate career-related guidance.

- Recommends career options based on assessment responses.
- Provides career match percentages.
- Explains educational qualifications and skills required for suggested careers.
- Generates short-term, medium-term, and long-term career development roadmaps.
- Helps users understand the preparation required for different career paths.

### 3.3 Learning Resources

Suggests learning materials based on career assessment information and selected career interests.

- Accepts career assessment reports for resource recommendations.
- Suggests courses, books, educational videos, documentation, notes, and practical projects.
- Identifies learning opportunities relevant to selected career paths.
- Connects career recommendations with practical skill development.

### 3.4 Profile Analysis

Evaluates professional information to help users improve their resumes and online profiles.

- Supports resume analysis against a target job role.
- Provides an ATS-style score, strengths, skill gaps, and improvement suggestions.
- Supports LinkedIn profile text analysis.
- Supports public GitHub profile analysis using the GitHub REST API.
- Helps users understand how effectively their professional profiles represent their qualifications and skills.

### 3.5 Job Readiness Analysis

Evaluates an individual's suitability for a specific job description.

- Analyses resume information against job requirements.
- Identifies matching skills and missing requirements.
- Provides a job readiness score.
- Suggests improvements to address identified skill gaps.
- Recommends relevant learning resources and practice projects.
- Generates interview preparation questions related to the target job role.

### 3.6 Job Recommendations

Helps users discover employment opportunities based on their skills and career interests.

- Extracts relevant skills from resume content.
- Uses the Adzuna Job Search API to retrieve job listings.
- Supports searches based on location and career field.
- Helps users explore employment opportunities relevant to their professional profiles.

### 3.7 User Account Management

Provides account registration, authentication, and session management.

- Phone-based user registration and login.
- Session-based authentication using Java Servlets.
- Logout functionality.
- PBKDF2 password hashing for secure password storage.

### 3.8 Feedback Management

Allows users to share their experience and suggestions.

- Provides a feedback submission interface.
- Processes submitted feedback through the backend.
- Stores feedback information in the MySQL database.

---

## 4. Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Java, JSP, Java Servlets |
| Server | Apache Tomcat 9 |
| Database | MySQL |
| Database Connectivity | JDBC |
| AI Integration | Google Gemini, OpenRouter |
| Job Search | Adzuna Job Search API |
| Profile Integration | GitHub REST API |
| Document Processing | PDF.js, Tesseract.js |
| Android | Android Studio, Java, WebView |

### Technology Overview

- **HTML, CSS, JavaScript:** Build the application interface, layouts, forms, and interactive functionality.
- **Java, JSP, and Servlets:** Handle backend processing, business logic, dynamic pages, and application requests.
- **Apache Tomcat:** Hosts and executes the Java web application.
- **MySQL and JDBC:** Provide relational data storage and database communication.
- **Google Gemini and OpenRouter:** Support AI-assisted career recommendations and analysis features.
- **Adzuna API:** Retrieves external job opportunities.
- **GitHub REST API:** Provides access to publicly available GitHub profile information.
- **PDF.js and Tesseract.js:** Support PDF processing and text extraction from supported image-based content.
- **Android WebView:** Provides mobile access to the existing web application.

## 5. Application Architecture

NextHorizon follows a web-based client-server architecture. The frontend communicates with the Java backend, which coordinates database operations, application processing, and external service integrations.

The architecture consists of the following components:

1. **Presentation Layer:** HTML, CSS, JavaScript, and JSP provide the user interface and display application information.
2. **Application Layer:** Java Servlets and supporting classes process requests, manage sessions, and implement application functionality.
3. **Database Layer:** MySQL stores user account information, assessment-related information, and feedback.
4. **AI Integration Layer:** Google Gemini and OpenRouter support AI-assisted recommendations and analysis.
5. **External Integration Layer:** Adzuna and GitHub APIs provide job listing and public profile information.
6. **Android Layer:** A Java-based Android WebView application provides access to the existing Tomcat-hosted web platform.

## 6. Database

The application uses MySQL as its relational database management system.

**Database Name:** `careerdb`

### Main Database Tables

| Table | Description |
|---|---|
| `users` | Stores user account and authentication-related information. |
| `assessments` | Stores career assessment information and results. |
| `feedback` | Stores feedback submitted by application users. |

JDBC is used to establish communication between the Java backend and the MySQL database.

## 7. Project Structure

The repository contains the web application source code, Java backend, database scripts, configuration templates, supporting libraries, and Android application.

The main components include:

- **Web Application:** JSP pages, HTML, CSS, and JavaScript resources.
- **Backend:** Java Servlets and supporting application classes.
- **Database:** SQL scripts and database-related resources.
- **Configuration:** Sample configuration files for external service settings.
- **Libraries:** Supporting dependencies required by the application.
- **Android Application:** Android Studio project containing the WebView-based mobile application.

## 8. Getting Started

### Prerequisites

- JDK 21
- Apache Tomcat 9
- MySQL Server
- MySQL Connector/J
- Android Studio (for Android development)

### Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/Srushti-Jadhav2115/AICareerGuide.git
```

**2. Configure the database**

- Start MySQL Server.
- Create a database named `careerdb`.
- Execute the relevant SQL scripts provided in the repository.

**3. Configure API settings**

Use the supplied sample configuration files to configure the required external API credentials, including the relevant AI and job search services.

Keep actual API credentials and private configuration files out of the public repository.

**4. Configure database connectivity**

Add MySQL Connector/J to the application's library folder and verify the database connection settings.

**5. Compile the Java source files**

Compile the Java source files and place the generated class files in the appropriate `WEB-INF/classes` directory, ensuring the required dependencies are available.

**6. Deploy the application**

Copy the configured web application folder into the Apache Tomcat `webapps` directory.

**7. Start the services**

Start MySQL Server and Apache Tomcat.

**8. Open the application**

Access NextHorizon through:

```text
http://localhost:8080/B46-77/index.jsp
```

## 9. Android Application

NextHorizon also includes an Android application developed using Android Studio and Java.

The Android application uses WebView technology to load the existing NextHorizon web application hosted on Apache Tomcat.

Rather than maintaining a separate backend, the Android application uses the existing Java Servlet backend, JSP pages, MySQL database, and external API integrations.

### Android Application Requirements

- Android Studio and the Android project configuration.
- A running Apache Tomcat server.
- An active MySQL database.
- Internet permission configured in the Android application.
- Network connectivity between the Android device and the computer hosting the web application.

For an Android emulator, the host computer can be accessed using `10.0.2.2` instead of `localhost`. For a physical Android device, the computer's accessible network IP address must be configured.

### Android App Screenshots

The following screenshots demonstrate the Android application's interface.

<table>
  <tr>
    <td align="center"><img src="screenshots/Screenshot%202026-12-16%20220310.png" width="220" alt="Android Screenshot 1"></td>
    <td align="center"><img src="screenshots/Screenshot%202026-12-16%20220357.png" width="220" alt="Android Screenshot 2"></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/Screenshot%202026-12-16%20220411.png" width="220" alt="Android Screenshot 3"></td>
    <td align="center"><img src="screenshots/Screenshot%202026-12-16%20220432.png" width="220" alt="Android Screenshot 4"></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/Screenshot%202026-12-16%20220456.png" width="220" alt="Android Screenshot 5"></td>
    <td align="center"><img src="screenshots/Screenshot%202026-12-16%20220514.png" width="220" alt="Android Screenshot 6"></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="screenshots/Screenshot%202026-12-16%20220529.png" width="220" alt="Android Screenshot 7"></td>
  </tr>
</table>

## 10. Security and Privacy

Security and responsible data handling are important considerations in NextHorizon.

The application incorporates the following measures:

- **Password Protection:** Uses PBKDF2 password hashing instead of storing passwords in plain text.
- **Session Management:** Uses Java Servlet sessions to maintain authenticated user access and supports logout functionality.
- **API Credential Protection:** Uses sample configuration files and excludes private credentials from public version control.
- **Assessment Data Privacy:** Removes personal details from assessment information before sending relevant responses to external AI services.

API credentials, database passwords, and other sensitive configuration values should always be maintained securely.

## 11. Future Enhancements

Future development of NextHorizon aims to expand the platform into a broader career assessment, guidance, and professional development ecosystem.

### 11.1 Professional Assessment Marketplace

Introduce a marketplace offering aptitude, reasoning, personality, IQ, and career suitability assessments.

- Collaborate with professional assessment institutes, psychologists, and career counselling organizations.
- Allow verified assessment providers to offer their tests through the platform.
- Provide both free assessments and paid professional testing services.
- Generate detailed reports covering individual strengths, interests, and abilities.
- Introduce professional interpretation and counselling options for selected assessments.

### 11.2 Institutional Partnerships

Expand NextHorizon to support schools, colleges, universities, and educational organizations.

- Introduce dedicated institutional accounts and dashboards.
- Provide career assessments to students through institutional partnerships.
- Support bulk assessment access and institutional subscription plans.
- Enable authorized counsellors to review student assessment reports.
- Provide aggregated insights into student interests and career preferences.

### 11.3 Professional Career Counselling

Connect users with qualified career counsellors and subject experts.

- Introduce online counselling appointments.
- Support assessment-based professional guidance.
- Allow users to book individual consultations.
- Provide specialized guidance for academic decisions and career transitions.

### 11.4 Career Development and Progress Tracking

Develop personalized career development dashboards.

- Track acquired skills, completed courses, and practical projects.
- Maintain individual learning and career development plans.
- Set short-term and long-term career goals.
- Update recommendations based on learning progress.

### 11.5 Advanced AI-Based Recommendations

Improve career and job matching capabilities.

- Introduce advanced skill matching and synonym detection.
- Improve recommendations using qualifications, interests, skills, and experience.
- Provide alternative career suggestions based on transferable skills.
- Enhance job readiness evaluation and career transition roadmaps.

### 11.6 Advanced Job and Recruitment Platform

Extend existing job discovery functionality.

- Integrate additional job listing providers.
- Introduce employer accounts and company profiles.
- Allow organizations to publish job and internship opportunities.
- Improve candidate-job matching.
- Introduce job application tracking.

### 11.7 Premium Services and Subscription Models

Introduce flexible service packages to support the long-term development of the platform.

- Premium career assessments and detailed analysis reports.
- Paid professional assessments and counselling services.
- Individual subscription plans.
- Institutional subscription packages.
- Partnerships with learning providers and assessment organizations.

### 11.8 Accessibility and Platform Improvements

- Introduce additional language support.
- Improve the Android mobile experience.
- Enhance application performance and reliability.
- Improve external API error handling.
- Strengthen data protection and privacy controls.

These enhancements aim to make NextHorizon a comprehensive platform connecting learners, educational institutions, professional assessment providers, career counsellors, learning resources, and employment opportunities.

## 12. Contributors

NextHorizon is developed collaboratively by:

- **Srushti Jadhav**
- **Snehal Shewale**

---

<div align="center">

### NextHorizon

**Explore Careers. Build Skills. Shape Your Future.**

*Supporting informed career decisions and professional growth.*

</div>
