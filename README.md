
# AI Mock Interview Platform

An AI-powered mock interview platform that helps candidates prepare for technical interviews through personalized questions, voice-based responses, and AI-generated feedback.

## Overview

The AI Mock Interview Platform provides an interactive interview experience where users can select their preferred role and difficulty level, answer AI-generated questions, and receive feedback on their performance.

The platform supports both typed and voice-based answers, making interview preparation more realistic and effective.

## Features

- **User Authentication:** Secure registration and login.
- **AI-Generated Questions:** Generate interview questions based on selected roles and difficulty levels using Google Gemini.
- **Voice-Based Responses:** Record answers and convert speech into text using AssemblyAI.
- **Text-to-Speech:** Listen to interview questions using Murf AI.
- **AI-Powered Feedback:** Receive feedback highlighting strengths and areas for improvement.
- **Interview History:** Store and review previous interview sessions.
- **Responsive Interface:** User-friendly interface for interview preparation.

## Tech Stack

### Frontend
- React.js
- Vite
- JavaScript
- HTML5
- CSS3

### Backend
- Node.js
- Express.js
- REST APIs

### Database
- MongoDB Atlas

### AI & External APIs
- Google Gemini API
- AssemblyAI
- Murf AI

### Tools
- Git
- GitHub
- Visual Studio Code
- Axios

## Project Structure

```text
AI-Mock-Interview-Platform/
│
├── client/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── main.jsx
│   └── package.json
│
├── server/
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   ├── services/
│   ├── server.js
│   └── package.json
│
└── README.md
```

## Application Workflow

1. Users register or log in to the platform.
2. Users select their interview role and difficulty level.
3. The Gemini API generates relevant interview questions.
4. Users submit answers through text or voice.
5. AssemblyAI converts voice responses into text.
6. Murf AI reads interview questions aloud.
7. The platform generates AI-powered performance feedback.
8. Interview results are saved in MongoDB Atlas for future reference.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Susmithadongari05/AI-Mock-Interview-Platform-2026.git
cd AI-Mock-Interview-Platform-2026
```

### 2. Install Frontend Dependencies

```bash
cd client
npm install
```

### 3. Install Backend Dependencies

Open another terminal:

```bash
cd server
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the server directory and configure the required credentials.

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
GEMINI_API_KEY=your_gemini_api_key
ASSEMBLYAI_API_KEY=your_assemblyai_api_key
MURF_API_KEY=your_murf_api_key
```

Use the actual variable names expected by your backend code. Never upload real API keys or passwords to GitHub.

### 5. Run the Application

Start the backend:

```bash
cd server
npm run dev
```

Start the frontend in another terminal:

```bash
cd client
npm run dev
```

Open the local frontend URL shown in your terminal.

## Future Improvements

- Add more interview categories.
- Improve performance analytics.
- Introduce additional interview practice modes.

## Author

**Susmitha Dongari**

- GitHub: https://github.com/Susmithadongari05
