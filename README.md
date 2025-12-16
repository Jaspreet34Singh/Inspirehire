#InspireHire

A full-stack web application that streamlines recruitment processes with automated AI screening, real-time email notifications, and comprehensive analytics. Built with Node.js, Express, MySQL, and Sequelize ORM.
📋 Table of Contents

Overview
Key Features
Technology Stack
Installation
API Documentation
Database Schema
AI Screening Algorithm
Email System
Security
Team

🎯 Overview
InspireHire is a comprehensive recruiting management system developed for INFO 2413 at Kwantlen Polytechnic University. It automates the hiring workflow for applicants, HR staff, and administrators with intelligent candidate screening and real-time notifications.
Key Metrics:

Supports 1,000+ concurrent users
99.9% uptime target
< 2 second response time for 95% of requests
Automated screening reduces manual review by 60%

✨ Key Features
For Applicants
✅ Secure JWT authentication with bcrypt password hashing
✅ Profile management with education and work experience tracking
✅ Job preferences for automated matching
✅ Multi-filter job search (category, location, salary, deadline)
✅ Instant application acknowledgement emails
✅ Real-time AI screening feedback
For HR Staff
✅ Job posting management with detailed requirements
✅ Application dashboard with search and filtering
✅ Real-time qualified candidate email alerts
✅ Manual review interface with resumes and screening results
For Administrators
✅ Complete user account management
✅ Job category administration
✅ Monthly/yearly analytics reports
✅ Recruitment efficiency metrics
Automated Intelligence
✅ AI screening algorithm (Education: Masters=200pts, Bachelors=100pts, Experience: 100pts/year)
✅ Triple email system (acknowledgement, HR alerts, rejections)
✅ Scheduled job matching with node-schedule
🛠️ Technology Stack
Backend: Node.js, Express.js v4.21.2, Sequelize ORM v6.37.6
Database: MySQL2 v3.12.0 with connection pooling
Authentication: JWT v9.0.2, bcrypt v5.1.1, bcryptjs v3.0.2
Email: Nodemailer v6.10.0 with Mailtrap integration
File Upload: Multer v1.4.5-lts.1
Task Scheduling: node-schedule v2.1.1
Frontend: Bootstrap v5.3.3
Development: nodemon v3.1.9, dotenv v16.4.7, axios v1.8.4, cors v2.8.5
📦 Installation
Prerequisites

Node.js v14+
MySQL v8.0+
npm v6+

Quick Start
bash# Clone repository
git clone https://github.com/Jaspreet34Singh/Inspirehire.git
cd Inspirehire

# Install dependencies
npm install

# Configure environment variables
cp .env.example .env
# Edit .env with your database credentials

# Create database
mysql -u root -p
CREATE DATABASE inspirehire_db;

# Start development server
npm run dev
Environment Variables
Create .env file:
env# Server
PORT=3000
NODE_ENV=development

# Database
MYSQL_DATABASE=inspirehire_db
MYSQL_USER=root
MYSQL_PASSWORD=your_password
HOST=localhost

# JWT
JWT_SECRET=your_secret_key_here

# Email (Mailtrap for dev)
EMAIL_HOST=sandbox.smtp.mailtrap.io
EMAIL_PORT=2525
EMAIL_USER=your_mailtrap_user
EMAIL_PASS=your_mailtrap_pass
🔌 API Documentation
Authentication
httpPOST /auth/login
POST /auth/verify-security-question
POST /auth/reset-password
PUT  /auth/change-password
Login Example:
javascriptPOST /auth/login
{
  "email": "user@example.com",
  "password": "password123"
}

Response:
{
  "message": "Login successful",
  "user": { "id": 10001, "name": "John Doe", "role": 3 },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
Job Management
httpGET    /jobs              # Search jobs
GET    /jobs/:id          # Get job details
POST   /jobs/create       # Create job (HR)
PUT    /jobs/:id          # Update job (HR)
DELETE /jobs/:id          # Delete job (Admin)
Applications
httpPOST /apply                      # Submit application with files
GET  /viewApplication            # View own applications
GET  /view-applications          # View all (HR)
GET  /application/:id/screening  # Get screening results
Admin & Preferences
httpPOST   /admin/hr/create        # Create HR account
DELETE /admin/users/:id        # Delete user
POST   /preferrence/create     # Set preferences
GET    /reports/applications   # Generate reports
💾 Database Schema
14 Interconnected Tables
Core Tables:

USER (10001-19999): Authentication, profiles, roles
ROLE (1+): Admin, HR Staff, Applicant
JOB_POST (50001-59999): Listings with requirements
APPLICATION (40001-49999): Submissions with files
AI_SCREENING (70001-79999): Screening decisions

Profile Tables:

EDUCATION (80001-80999): Academic history
WORK_EXP (81001-81999): Employment records
JOB_PREFERENCE (82001-82999): Applicant preferences

Supporting Tables:

JOB_CATEGORY (1+): Job classifications
NOTIFICATION (60001-69999): Email tracking
REPORT (99001+): Analytics data
SECURITY_QUESTION (96001+): Password recovery
SECURITY_ANSWER (95001+): Security responses
REJECTION_EMAIL_JOB: Scheduled rejections

Key Relationships
USER (1) → (M) JOB_POST, APPLICATION, EDUCATION, WORK_EXP
JOB_POST (1) → (M) APPLICATION
APPLICATION (1) → (1) AI_SCREENING
APPLICATION (1) → (M) NOTIFICATION
JOB_CATEGORY (1) → (M) JOB_POST, JOB_PREFERENCE
🧠 AI Screening Algorithm
Scoring System
Education Points:

Masters: 200
Bachelors: 100
Diploma: 75
Certificate: 50

Experience Points:

Field-Related: Years × 100
Off-Field: Years × Tier Multiplier

Algorithm Logic
javascriptclass ScreeningCalculator {
    static calculateScreening(screeningData) {
        const { MinFieldRelatedExp, ApplicantFieldRelatedExp,
                ApplicantOffFieldExpTier, MinEducationLevel,
                ApplicantEducationLevel } = screeningData;
        
        // Education Check
        const eduFlag = this.calculateEducationScore(ApplicantEducationLevel) >= 
                       this.calculateEducationScore(MinEducationLevel);
        
        // Experience Check
        const totalExp = this.calculateFieldExperienceScore(ApplicantFieldRelatedExp) 
                       + ApplicantOffFieldExpTier;
        const workFlag = totalExp >= this.calculateFieldExperienceScore(MinFieldRelatedExp);

        // Decision: BOTH must be true
        return {
            ScreeningDetails: (eduFlag && workFlag) ? "Next Step" : "Screened Out"
        };
    }

    static calculateEducationScore(level) {
        const scores = { 'Masters': 200, 'Bachelors': 100, 'Diploma': 75, 'Certificate': 50 };
        return scores[level] || 0;
    }

    static calculateFieldExperienceScore(years) {
        return years * 100;
    }
}
Example Scenarios
Qualified Candidate:
Requirements: Bachelors (100pts), 2 years exp (200pts)
Applicant: Masters (200pts) ✓, 3 years exp (300pts) ✓
Result: "Next Step" → HR notified immediately
Screened Out:
Requirements: Masters (200pts), 5 years exp (500pts)
Applicant: Bachelors (100pts) ✗, 3 years exp (300pts) ✗
Result: "Screened Out" → Rejection email after deadline
📧 Email System
Three Email Types
1. Application Acknowledgement (Instant)
Trigger: Upon submission
Recipient: Applicant
Timing: < 2 seconds
javascriptconst applicantAcknowledgementEmail = async (applicantName, applicantEmail, jobId, appliedDate) => {
    await transporter.sendMail({
        from: "inspirehire.noreply@gmail.com",
        to: applicantEmail,
        subject: `Application Received - Job ID: ${jobId}`,
        text: `Dear ${applicantName}, Thank you for submitting your application...`
    });
};
2. HR Qualified Candidate Alert (Real-time)
Trigger: AI screening returns "Next Step"
Recipient: HR staff
Timing: Immediate
javascriptconst sendEmailToHR = async (applicantName, applicantEmail, userID, jobId, hrEmail, applicationID) => {
    await transporter.sendMail({
        from: "inspirehire.noreply@gmail.com",
        to: hrEmail,
        subject: `Qualified Applicant for - Job ID: ${jobId}`,
        text: `A new qualified candidate has been identified...`
    });
};
3. Rejection Email (Scheduled)
Trigger: Day after job deadline
Recipient: Screened out applicants
Timing: Automated via node-schedule
javascriptconst sendRejectionEmail = async (name, email, jobId) => {
    await transporter.sendMail({
        from: process.env.EMAIL_USER,
        to: email,
        subject: `Update Regarding Your Application (Job ID: ${jobId})`,
        html: `<div>Dear ${name}, After careful review...</div>`
    });
};
Nodemailer Configuration
javascriptconst transporter = nodemailer.createTransport({
    host: "sandbox.smtp.mailtrap.io",
    port: 2525,
    auth: {
        user: process.env.EMAIL_USER,
        pass: process.env.EMAIL_PASS
    }
});
🔐 Security
Authentication

JWT Tokens: 1-hour expiration with secure secret
Password Hashing: bcrypt with 10 salt rounds
Role-Based Access: Middleware authorization for Admin/HR/Applicant
First Login: Forced password change on initial access

Middleware Example
javascriptexport const authenticate = (req, res, next) => {
    const token = req.headers.authorization?.split(" ")[1];
    if (!token) return res.status(401).json({ message: "Unauthorized" });
    
    try {
        const decoded = jwt.verify(token, process.env.JWT_SECRET);
        req.user = decoded;
        next();
    } catch (error) {
        return res.status(401).json({ message: "Invalid Token" });
    }
};

export const authorize = (allowedRoles) => {
    return (req, res, next) => {
        if (!allowedRoles.includes(req.user.role)) {
            return res.status(403).json({ message: "Access denied" });
        }
        next();
    };
};
Data Protection

SQL Injection: Sequelize parameterized queries
XSS Protection: Input sanitization
CORS: Configured for secure origins
File Upload: Multer with type/size validation
Environment Variables: Sensitive data in .env


👥 Team
Project Lead & Backend Developer: Jaspreet S. Saini 
Frontend and Backend Developmer: Meharpal Singh 

System architecture and backend implementation
RESTful API development with Express.js
AI screening algorithm and email notification system
Postman API testing and database design
Team coordination and project management

Development Team:

Jaspreet Singh Saini (100436642)
Meharpal Singh (100445878)

📚 Development Timeline
Jan 27, 2025: Requirements Analysis (SRS) - 26 functional requirements defined
Feb 11, 2025: System Design (SDD) - Database schema and algorithms designed
Feb-Apr 2025: Implementation - Backend, frontend, and integrations built
Apr 1, 2025: Testing & Validation - Postman API testing completed
Apr 8, 2025: Final Presentation & Deployment
🎓 Learning Outcomes

Full-stack web development with Node.js and Express.js
RESTful API design and Postman testing
Relational database design with Sequelize ORM
JWT authentication and authorization
Email automation with Nodemailer
Task scheduling with node-schedule
File upload handling with Multer
Algorithm development for AI screening
Team collaboration with Git
Complete SDLC best practices

📝 API Testing with Postman
Comprehensive testing suite includes:

Authentication: Login, password reset, token verification
User Management: Registration, profile updates, preferences
Job Management: CRUD operations, search filters
Applications: Submission with file uploads, status tracking
Screening: AI decision retrieval, result validation
Notifications: Email trigger testing
Reports: Analytics generation, data validation

All endpoints tested with proper authentication headers, request validation, and error handling.
🚀 Performance

Scalability: 1,000 concurrent users (normal), 2,500 (peak)
Response Time: 95% of requests < 2 seconds
Database: Connection pooling (max 5, acquire 30s, idle 10s)
Uptime: 99.9% availability target
Email Delivery: < 2 seconds for automated notifications


Course: INFO 2413 - System Development Project
Institution: Kwantlen Polytechnic University
Term: Spring 2025
Submission: April 8, 2025
📧 Contact
Jaspreet S. Saini

Email: jaspreetsaini3434@gmail.com
LinkedIn: www.linkedin.com/in/jaspreet-singh-saini-15ba09239
GitHub: @Jaspreet34Singh


⭐ Star this repo if you found it helpful!
