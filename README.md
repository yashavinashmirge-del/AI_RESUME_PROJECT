# AI Resume and Interview Preparation
 
A full-stack MERN application that compares your profile with a job description using Google Gemini. It generates an interview preparation report and a resume tailored to the role, downloadable as a PDF.
 
## Features
 
- User registration, login and logout with JWT stored in cookies and a token blacklist
- Resume upload (PDF) with text extraction
- AI-generated interview report:
  - Match score (0 to 100)
  - Technical and behavioral questions, each with the interviewer's intention and an answer guide
  - Skill gaps rated low, medium or high
  - Day-wise preparation plan
- History of your previous reports
- Tailored, ATS-friendly resume exported as a PDF
 
## Tech Stack
 
| Layer | Technologies |
| --- | --- |
| Frontend | React 19, Vite, React Router 7, Axios, SCSS |
| Backend | Node.js, Express 5, Multer, pdf-parse |
| Database | MongoDB with Mongoose |
| AI | Google Gemini (`@google/genai`), Zod schemas for structured output |
| Auth | JSON Web Tokens, bcryptjs, cookie-parser |
| PDF generation | Puppeteer |
 
## How It Works
 
1. The user pastes a job description, uploads a resume and optionally adds a short self-description.
2. The backend extracts the resume text and sends all inputs to Gemini.
3. Gemini returns a structured JSON report, which is saved in MongoDB.
4. For the resume download, Gemini writes the resume as HTML and Puppeteer converts it to PDF.
 
## Project Structure
 
```
AI_RESUME_PROJECT/
├── Backend/
│   ├── server.js
│   └── src/
│       ├── app.js
│       ├── config/          # Database connection
│       ├── controllers/     # Auth and interview logic
│       ├── middlewares/     # Auth and file upload
│       ├── models/          # User, report, token blacklist
│       ├── routes/
│       └── services/        # Gemini and PDF generation
└── Frontend/
    └── src/
        ├── features/
        │   ├── auth/        # Login, register, protected routes
        │   └── interview/   # Home and report pages
        ├── app.routes.jsx
        └── main.jsx
```
 
## Getting Started
 
### Prerequisites
 
- Node.js 20.19+ or 22.12+
- A MongoDB instance (local or MongoDB Atlas)
- A Google Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey)
 
### 1. Clone the repository
 
```bash
git clone https://github.com/yashavinashmirge-del/AI_RESUME_PROJECT.git
cd AI_RESUME_PROJECT
```
 
### 2. Set up the backend
 
```bash
cd Backend
npm install
```
 
Create a `.env` file inside `Backend/`:
 
```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
GOOGLE_GENAI_API_KEY=your_gemini_api_key
```
 
Start the server:
 
```bash
npm run dev
```
 
The API runs at `http://localhost:3000`.
 
### 3. Set up the frontend
 
In a second terminal, from the project root:
 
```bash
cd Frontend
npm install
npm run dev
```
 
The app runs at `http://localhost:5173`.
 
## API Endpoints
 
### Authentication
 
| Method | Endpoint | Description | Auth |
| --- | --- | --- | --- |
| POST | `/api/auth/register` | Register a new user | No |
| POST | `/api/auth/login` | Log in with email and password | No |
| GET | `/api/auth/logout` | Log out and blacklist the token | No |
| GET | `/api/auth/get-me` | Get the current user | Yes |
 
### Interview
 
| Method | Endpoint | Description | Auth |
| --- | --- | --- | --- |
| POST | `/api/interview/` | Generate a report (`multipart/form-data`: `resume`, `jobDescription`, `selfDescription`) | Yes |
| GET | `/api/interview/` | List your reports | Yes |
| GET | `/api/interview/report/:interviewId` | Get one report | Yes |
| POST | `/api/interview/resume/pdf/:interviewReportId` | Download the tailored resume PDF | Yes |
 
## Current Limitations
 
- A PDF resume is required; DOCX and self-description-only input are not yet supported.
- Maximum upload size is 3 MB.
- The API and frontend URLs are set to `localhost` in the code.
 
## Future Improvements
 
- DOCX resume support
- Input validation and clearer error messages
- Environment-based URLs for deployment
- Automated tests
 
## Author
 
**Yash Mirge**
GitHub: [@yashavinashmirge-del](https://github.com/yashavinashmirge-del)
 
