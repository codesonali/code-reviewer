# 🚀 AI-Powered Code Reviewer

An AI-powered full-stack SaaS application that analyzes source code, detects potential issues, suggests improvements, and generates optimized code using **Llama 3.1 (OpenRouter API)**. The platform supports secure user authentication with **Google OAuth** and **JWT**, provides **guest access**, and stores review history for authenticated users.

## 🌐 Live Demo

🔗 **Live Application:** https://your-live-link.netlify.app

## 📸 Screenshots

> Add screenshots of your application here.

- Login Page
- Code Editor
- AI Review Result
- Review History

---

# ✨ Features

- 🤖 AI-powered code review using Llama 3.1
- 💡 Optimized code suggestions
- 🐞 Bug detection and improvement recommendations
- 🔐 JWT Authentication
- 🔑 Google OAuth Login
- 👤 Guest Mode (No Login Required)
- 📜 Review History (Authenticated Users)
- 💻 Monaco Code Editor
- 🌙 Modern Responsive UI
- ⚡ Fast REST API Communication
- ☁️ Cloud Deployment

---

# 🏗️ Project Architecture

```
                   User
                     │
                     ▼
            React Frontend
                     │
             Axios REST API
                     │
                     ▼
          Node.js + Express Backend
           │                   │
           │                   │
           ▼                   ▼
     MongoDB Atlas       OpenRouter API
     (User & History)      (Llama 3.1)
```

---

# 🛠 Tech Stack

## Frontend

- React.js
- Vite
- Tailwind CSS
- Axios
- Monaco Editor
- Lucide React
- Framer Motion

## Backend

- Node.js
- Express.js
- Passport.js
- Google OAuth 2.0
- JWT Authentication
- Axios
- dotenv

## Database

- MongoDB Atlas
- Mongoose

## AI Integration

- OpenRouter API
- Llama 3.1

## Deployment

- Frontend → Netlify / Vercel
- Backend → Render
- Database → MongoDB Atlas

---

# 📂 Folder Structure

```
AI-Code-Reviewer
│
├── frontend
│   ├── src
│   │   ├── pages
│   │   ├── components
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
│
├── backend
│   ├── middleware
│   ├── models
│   ├── server.js
│   ├── package.json
│   └── .env
│
└── README.md
```

---

# ⚙️ Installation

## Clone Repository

```bash
git clone https://github.com/yourusername/your-repository.git
```

---

## Backend Setup

```bash
cd backend
npm install
```

Create `.env`

```env
MONGO_URI=your_mongodb_uri

JWT_SECRET=your_secret

OPENROUTER_API_KEY=your_openrouter_api_key

GOOGLE_CLIENT_ID=your_google_client_id

GOOGLE_CLIENT_SECRET=your_google_client_secret

CLIENT_URL=http://localhost:5173
```

Start Backend

```bash
node server.js
```

---

## Frontend Setup

```bash
cd frontend
npm install
```

Create `.env`

```env
VITE_API_URL=http://localhost:5000
```

Start Frontend

```bash
npm run dev
```

---

# 🚀 Deployment

## Backend (Render)

Environment Variables

```env
MONGO_URI=
JWT_SECRET=
OPENROUTER_API_KEY=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
CLIENT_URL=https://your-frontend-url.netlify.app
```

---

## Frontend (Netlify/Vercel)

Environment Variable

```env
VITE_API_URL=https://your-backend.onrender.com
```

---

# 🔑 Authentication Flow

```
User

↓

Google Login

↓

Google OAuth

↓

Backend Verification

↓

JWT Token Generated

↓

Stored in LocalStorage

↓

Authenticated Requests

↓

User History
```

---

# 👤 Guest Flow

```
Guest

↓

Review Code

↓

No Authentication

↓

History Not Saved
```

---

# 🤖 AI Review Workflow

```
User Writes Code

↓

React Frontend

↓

Axios POST Request

↓

Express Backend

↓

OpenRouter API

↓

Llama 3.1

↓

JSON Response

↓

Frontend Displays

• Summary
• Suggestions
• Optimized Code
```

---

# 📡 REST APIs

| Method | Endpoint | Description |
|---------|----------|-------------|
| POST | `/api/login` | User Login |
| POST | `/api/register` | User Registration |
| POST | `/api/review` | AI Code Review |
| GET | `/api/history` | Fetch Review History |
| GET | `/auth/google` | Google Login |
| GET | `/auth/google/callback` | OAuth Callback |

---

# 🗄 Database Schema

## User

```javascript
{
 email,
 password,
 googleId,
 createdAt
}
```

## History

```javascript
{
 userId,
 code,
 result,
 createdAt
}
```

---

# 🚀 Challenges Solved

- Google OAuth Redirect URI mismatch
- MongoDB Atlas IP Access configuration
- Environment variable management
- CORS issues
- Render deployment debugging
- Linux case-sensitive import issues
- OpenRouter JSON parsing
- Authentication & Authorization

---

# 🔮 Future Enhancements

- Multiple AI Models
- AI Chat Assistant
- Team Collaboration
- Code Comparison
- PDF Export
- Syntax Highlighting Improvements
- Subscription Plans
- Analytics Dashboard

---

# 💼 Resume Highlights

- Developed a full-stack AI-powered Code Reviewer using React.js, Node.js, Express.js, MongoDB, and Mongoose.
- Integrated Llama 3.1 via OpenRouter API to provide automated code analysis, bug detection, and optimization suggestions.
- Implemented JWT Authentication, Google OAuth, REST APIs, and cloud deployment on Render and Netlify/Vercel.

---



---
