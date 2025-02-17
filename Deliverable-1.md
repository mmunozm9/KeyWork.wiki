KeyWork Wiki

# 1. Introduction
KeyWork is a web application designed to bridge the gap between traditional paper-based resumes and digital recruitment solutions. It provides an efficient way for employers to manage resumes and for applicants to digitize and optimize their job applications.  

## 1.1 Purpose
The purpose of KeyWork is to simplify and enhance the resume submission process by integrating physical and digital CVs into a single streamlined system. This platform allows users to:  
- Upload their CVs through a **Collection Point**.  
- Convert physical resumes into a **digital format** via scanning technology.  
- Record their resumes using **voice input** for automatic keyword extraction.  
- Enable **employers** to search and filter candidates based on extracted keywords and structured CV data.  

## 1.2 Scope
KeyWork will serve as a **centralized system** for CV submission, processing, and employer search functionalities. The system will:  
- Support **physical resume scanning** at designated collection points.  
- Implement **AI-driven keyword extraction** to categorize applicants.  
- Allow **voice-based resume creation** using predefined questions.  
- Provide **secure storage and retrieval** of digitized resumes.  
- Offer **search and filtering features** for employers to find suitable candidates.  
- Integrate with **ATS (Applicant Tracking Systems)** used by companies.  

## 1.3 Product Overview

### 1.3.1 Product Perspective
 
KeyWork integrates modern AI technologies to enhance traditional resume submission and management. Unlike conventional job platforms, which primarily rely on manual input and document uploads, KeyWork introduces **automated digitization** and **voice-based resume generation**, offering a seamless bridge between physical and digital CVs.  

KeyWork will be developed using **Django (Python)** as the backend framework, ensuring scalability and robustness. The platform will leverage **OCR (Optical Character Recognition)** for resume scanning and **Speech-to-Text AI** for voice-based CV creation.  

### 1.3.2 Product Functions
KeyWork provides the following core functionalities:  
- **CV Upload & Digitization** – Candidates can upload or drop off their resumes at collection points for automated processing.  
- **Voice-Based Resume Creation** – Candidates can generate structured CVs through a guided voice interview.  
- **AI-Driven Keyword Extraction** – The system automatically extracts relevant keywords from CVs and categorizes candidates accordingly.  
- **Employer Search & Filtering** – Employers can search for candidates based on extracted skills and experience.  
- **ATS Integration** – Companies can integrate KeyWork with their Applicant Tracking Systems (ATS) for a seamless hiring process.  
- **Candidate Notifications** – Candidates receive updates when an employer views their profile.  

### 1.3.3 User Characteristics

KeyWork targets two primary user groups:  

**Job Seekers (Candidates)**  
- May have limited access to digital tools or prefer traditional paper CVs.  
- May struggle with structuring their resumes properly.  
- Need an easy, guided process to create or digitize their resumes.  

**Employers & Recruiters**  
- Need a **quick and efficient** way to filter and shortlist candidates.  
- Require structured resumes for easy evaluation.  
- May already use **ATS (Applicant Tracking Systems)** for recruitment and require integration.  

KeyWork is designed to **reduce hiring friction** and **increase accessibility** for both job seekers and employers by merging traditional and digital application methods.  

### 1.4 Definitions
- OCR (Optical Character Recognition): Technology used to extract text from scanned images.

- ATS (Applicant Tracking System): Software used by employers to manage recruitment.

- Keyword Extraction: AI-based method to identify relevant terms from resumes.

# 2. References
### Software References
- Backend:

- [Django 5.1.6](https://docs.djangoproject.com/en/5.1/releases/5.1.6/)
- [Python 3.12.4](https://www.python.org/downloads/release/python-3124/)

## Frontend:

- [HTML](https://developer.mozilla.org/en-US/docs/Web/HTML)
- [CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)
- [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

## APIs y Servicios Externos:

- [Whisper API](https://openai.com/index/whisper/)
- [Tesseract OCR](https://pypi.org/project/pytesseract/) 
- [OpenCV](https://docs.opencv.org/4.x/index.html)
- [SendGrid](https://www.twilio.com/docs/sendgrid)
- [Lever API-ATS](https://hire.lever.co/developer/documentation)

## Infraestructura y DevOps:

- [Git y GitHub](https://github.com)



 
# 3. Specific Requirements

1. **User Authentication API**
- **Purpose:** Verify user credentials and manage session tokens.
- **Input:** Email and password via login form.
- **Output:** Authentication token or error message.
- **Validation:** Minimum 8 characters, 1 uppercase, 1 special character.
- **Timing:** ≤ 2s for 95% of requests.
- **Data Format:** JSON (bcrypt encrypted passwords, JWT tokens).
- **Errors:** 401 Unauthorized for failed authentication.

2. **User Management Interface**
- **Purpose:** Manage user accounts (create, update, delete).
- **Input:** User details (name, email, role, status) from admin dashboard.
- **Output:** Confirmation message or error.
- **Validation:** Name ≤ 50 characters, valid email format.
- **Timing:** ≤ 3s.
- **Data Format:** JSON.
- **Errors:** 400 Bad Request for validation failures.

3. **Task Management API**
- **Purpose:** Handle task operations (create, modify, delete).
- **Input:** Task details (name, description, due date, priority).
- **Output:** Confirmation or validation error.
- **Validation:** Date ≤ 2 years in future; priority: low, medium, high.
- **Timing:** ≤ 2s.
- **Data Format:** JSON (ISO 8601 timestamps).
- **Errors:** 400 Bad Request for invalid inputs.

4. **Notification System Interface**
- **Purpose:** Send real-time notifications.
- **Input:** Events from task module and user settings.
- **Output:** Email, push, and in-app alerts.
- **Timing:** ≤ 5s.
- **Data Format:** JSON (FCM standards for push notifications).
- **Errors:** 500 Internal Server Error for delivery issues.

5. **Reporting and Analytics Module**
- **Purpose:** Generate system usage and performance reports.
- **Input:** Task statuses, timestamps, activity logs.
- **Output:** PDF/CSV reports.
- **Timing:** ≤ 5s for ≤ 100,000 records.
- **Data Format:** SQL query output.
- **Errors:** 408 Timeout if exceeded.

6. **Third-Party Integrations API**
- **Purpose:** Integrate with external services such as Google Drive, Slack, email services, and Applicant Tracking Systems (ATS).
- **Input:** User credentials, settings, and ATS-specific data (e.g., candidate profiles, job postings).
- **Output:** Synchronization success, candidate status updates, or error messages.
- **Timing:** ≤ 3s.
- **Data Format:** JSON, XML (following industry-standard ATS schemas when applicable).
- **Authentication:** OAuth 2.0 for ATS integrations.
- **Errors:** 403 Forbidden for failed authentication; 400 Bad Request for incorrect ATS data format.
- **Supported ATS Systems:** Greenhouse, Lever, SmartRecruiters, Workable (with potential for more via configuration).

7. **Web Application UI**
- **Purpose:** Provide the primary user interface.
- **Input:** Form submissions, button clicks, search queries.
- **Output:** Dynamic web pages and modals.
- **Timing:** Real-time interaction.
- **Data Format:** JSON (RESTful API responses).
- **Errors:** 400 Bad Request for invalid inputs.

8. **Database Interface**
- **Purpose:** Manage storage and retrieval of system data.
- **Input:** User actions, API requests, background jobs.
- **Output:** Structured data responses.
- **Timing:** ≤ 500ms (standard queries), ≤ 2s (complex queries).
- **Data Format:** SQL (PostgreSQL).
- **Errors:** 500 Internal Server Error if query fails.

9. **OCR Image Processing Interface**
- **Purpose:** Extract text from images of handwritten or printed resumes.
- **Input:** Image files (JPG, PNG, PDF) uploaded by users.
- **Output:** Extracted text in plain text or JSON format.
- **Validation:** Image resolution ≥ 300 DPI recommended for accuracy.
- **Timing:** ≤ 5s for images ≤ 2MB.
- **Data Format:** JSON with extracted fields (name, contact info, skills).
- **Errors:** 415 Unsupported Media Type for invalid image formats.

## 3.2 Functions

**App Collection Point**
- **FR01:** The Collection Point shall allow users to upload CVs.
- **FR02:** The Home Page shall display the available CV upload options.
- **FR03:** If the user prefers the digitized CV option, the Collection Point shall verify whether the CV is already digitized.
- **FR04:** If the CV is not digitized, the Collection Point shall digitize it automatically.
- **FR05:** If the user prefers to record their CV via voice input, the Collection Point shall provide basic questions for the user to respond to.
- **FR06:** The Collection Point shall show a success message when a CV is uploaded correctly.
- **FR07:** The Collection Point shall allow users to preview their uploaded CVs before submission.

**App 📂 CV Management & AI Processing**
- **FR08:** The AI system shall extract keywords from the CVs and categorize candidates based on relevant skills.
- **FR09:** The system shall store all digitized CVs securely in the database.
- **FR10:** If the user's CV is already digitized, the Collection Point shall allow them to download it.
- **FR11:** Candidates shall be able to update or delete their uploaded CVs.
- **FR12:** Employers shall be able to search and filter candidates based on extracted keywords.
- **FR13:** The platform shall notify candidates when an employer views their CV.

**App 🤖 AI-Powered Enhancements (Optional / Could Features)**
- **FR14:** Employers could receive AI-generated candidate recommendations based on job postings.
- **FR15:** Candidates could have the option to add a short introductory video along with their CV.
- **FR16:** The system could support multi-language CV processing and keyword extraction.
- **FR17:** The AI system could validate CVs for missing or incorrect information and suggest improvements.

**App 🔗 Integrations & Security**
- **FR18:** The platform should enable integration with ATS (Applicant Tracking System) tools used by companies.
- **FR19:** The system shall implement user authentication and authorization to protect sensitive CV data.
- **FR20:** Employers shall have controlled access to candidate profiles to ensure data privacy compliance.


## 3.3 Usability Requirements

- **US-01:** The web app shall provide a simple and intuitive interface for applicants to submit physical or digital resumes with minimal steps.

- **US-02:** The web app shall accurately scan and categorize physical resumes using OCR technology.

- **US-03:** The web app shall support voice input for structured resume creation with real-time speech-to-text conversion.

## 3.4 Performance Requirements

- **PR-01: ** The web app shall process and digitize a scanned resume within 5 seconds.

- **PR-02: ** The voice-to-text feature shall convert and display the transcribed text with less than a 15-second delay after input.

- **PR-03: ** The web app shall support simultaneous resume processing for at least 3 users concurrently without performance degradation.

- **PR-04: ** The web app shall load the main dashboard within 3 seconds on a stable internet connection.

## 3.5 Logical Database Requirements

- **LDB-01:**  The database shall store and manage both physical and digital resumes, ensuring each resume has a unique identifier for tracking.

- **LDB-02:** The database shall maintain a relational structure with normalized tables (at least 3NF) to ensure data integrity and minimize redundancy.

- **LDB-03:** The database shall store user profiles with personal information, education, work experience, and skills, ensuring structured and efficient retrieval.

## 3.6 Design Constraints

The KeyWork system is subject to the following design constraints:
The system must be compatible with existing legacy systems, ensuring seamless integration with pre-existing databases and APIs. Compliance with data protection regulations, such as GDPR and ISO 27001, is mandatory to maintain data privacy and security.
Performance and scalability requirements dictate that response times should not exceed 2 seconds for 95% of requests, and the architecture must support a 50% increase in active users without significant performance degradation. Security measures must include TLS 1.2 or higher encryption for all communications and multi-factor authentication (MFA) for system access.
Data storage must ensure 99.9% availability, with redundancy mechanisms in place. Critical information cannot be cached for more than 24 hours without synchronization with the primary server. The backend must be developed using Node.js with Express, with PostgreSQL as the database, and only open-source technologies approved by the architecture team should be used.
User interfaces must be compatible with the latest versions of Google Chrome, Firefox, and Microsoft Edge. The design must follow Responsive Design principles, ensuring an optimal user experience across both desktop and mobile devices.
# 4. Video
- Video Link: 
