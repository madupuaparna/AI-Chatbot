# NeuraAI

**An AI-powered conversational assistant with persistent chat history, conversation management, and shareable links.**

NeuraAI is a full-stack chat application that pairs a React frontend with a Flask REST API, SQLite persistence, and Google Gemini for intelligent responses. Users can start conversations, manage a searchable sidebar history, edit and regenerate messages, and share read-only links — all through a modern dark-themed interface.

### 🌐 Live Demo

[![Open NeuraAI](https://img.shields.io/badge/🌐%20Open%20NeuraAI-Live%20Demo-8A2BE2?style=for-the-badge)](https://neuraai-frontend-mbxk.onrender.com/)
![NeuraAI](screenshots/1.png)

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [API Reference](#api-reference)
- [Screenshots](#screenshots)
- [Roadmap](#roadmap)
- [Author](#author)
- [License](#license)

---

## Features

### AI Chat
- Real-time conversations powered by **Google Gemini API**
- Full conversation context sent with each request
- Structured system prompt for clear, concise technical answers
- Graceful fallback when the AI service is unavailable
- Loading indicators and optimistic UI updates

### Conversation Management
- Create conversations on first message (no empty “New Chat” clutter)
- Auto-generated titles from the first user message
- **Rename**, **pin**, **archive**, and **delete** conversations
- Search conversations by title
- Pinned chats stay at the top of the sidebar

### Message Tools
- **Markdown** rendering with GitHub Flavored Markdown (GFM)
- Syntax-highlighted **code blocks** with one-click copy
- Copy any message to clipboard
- **Edit user messages** and regenerate the assistant reply from that point
- Timestamps on every message (IST-adjusted)

### Sharing
- Generate shareable read-only links for any conversation
- Public `/shared/:token` endpoint — no authentication required
- One-click copy share URL to clipboard

### User Interface
- Dark theme with responsive layout
- Collapsible sidebar
- Animated landing screen with quick-start suggestion chips
- Auto-resizing message input (Enter to send, Shift+Enter for newline)
- Toast notifications for user actions

---

## Tech Stack

| Layer        | Technology                                      |
| ------------ | ----------------------------------------------- |
| Frontend     | React, Vite, Tailwind CSS, React Markdown       |
| Backend      | Python, Flask, REST API                         |
| Database     | SQLite                                          |
| AI           | Google Gemini API                               |
| Icons        | React Icons (Feather, Phosphor)                 |
| Highlighting | react-syntax-highlighter (Prism, One Dark)      |

---

## Architecture

```
┌─────────────┐     REST (JSON)      ┌──────────────┐
│   React     │ ◄──────────────────► │    Flask     │
│  Frontend   │                      │   Backend    │
└─────────────┘                      └──────┬───────┘
                                            │
                              ┌─────────────┴─────────────┐
                              ▼                           ▼
                      ┌──────────────┐           ┌──────────────┐
                      │ Gemini API   │           │   SQLite     │
                      │ (AI responses)│           │ (chat history)│
                      └──────────────┘           └──────────────┘
```

**Request flow**

1. User sends a message from the React UI.
2. Frontend calls `POST /chat` with `conversation_id` and `message`.
3. Backend saves the user message, builds a prompt from full history, and calls Gemini.
4. Assistant reply is saved to SQLite and returned to the frontend.
5. Frontend reloads messages so IDs and timestamps match the database.

---

## Project Structure

```
NeuraAI/
├── frontend/
│   ├── src/
│   │   ├── App.jsx              # Main UI — chat, sidebar, sharing
│   │   └── services/
│   │       └── api.js           # Axios API client
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── app.py                   # Flask app entry point
│   ├── config.py
│   ├── requirements.txt
│   ├── routes/
│   │   └── chat_routes.py       # REST endpoints
│   ├── services/
│   │   └── gemini_service.py    # Gemini API integration
│   └── database/
│       ├── database.py          # SQLite CRUD operations
│       └── chatbot.db           # Database file (auto-created)
│
├── screenshots/
└── README.md
```

---

## Getting Started

### Prerequisites

- **Python** 3.8+
- **Node.js** 18+ and npm
- **Google Gemini API key** — [Get one here](https://aistudio.google.com/app/apikey)

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/NeuraAI.git
cd NeuraAI
```

### 2. Backend setup

```bash
cd backend
python -m venv .venv
```

**Windows**
```bash
.venv\Scripts\activate
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

```bash
pip install -r requirements.txt
```

Create a `.env` file in `backend/`:

```env
GEMINI_API_KEY=your_gemini_api_key_here
FRONTEND_URL=http://localhost:5173
```

Start the server:

```bash
python app.py
```

Backend runs at **http://127.0.0.1:5000**

### 3. Frontend setup

Open a new terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend runs at **http://localhost:5173**

---

## Environment Variables

| Variable         | Required | Default                  | Description                          |
| ---------------- | -------- | ------------------------ | ------------------------------------ |
| `GEMINI_API_KEY` | Yes      | —                        | Google Gemini API key                |
| `FRONTEND_URL`   | No       | `http://localhost:3000`  | Base URL used when building share links |

> **Note:** Set `FRONTEND_URL` to your deployed frontend URL in production so share links resolve correctly.

---

## API Reference

### Health

| Method | Endpoint | Description        |
| ------ | -------- | ------------------ |
| `GET`  | `/`      | Backend health check |

### Conversations

| Method   | Endpoint                        | Description                          |
| -------- | ------------------------------- | ------------------------------------ |
| `GET`    | `/conversations`                | List all conversations               |
| `POST`   | `/conversations`                | Create a new conversation            |
| `PUT`    | `/conversations/<id>`           | Rename a conversation                |
| `DELETE` | `/conversations/<id>`           | Delete a conversation and its messages |
| `PUT`    | `/conversations/<id>/pin`         | Toggle pin status                    |
| `PUT`    | `/conversations/<id>/archive`     | Toggle archive status                |
| `POST`   | `/conversations/<id>/share`       | Generate or return a share link      |

### Messages & Chat

| Method | Endpoint              | Description                                      |
| ------ | --------------------- | ------------------------------------------------ |
| `GET`  | `/messages/<id>`      | Get all messages for a conversation              |
| `PUT`  | `/messages/<id>`      | Edit a message                                   |
| `POST` | `/chat`               | Send a message and receive an AI response        |
| `POST` | `/chat/regenerate`    | Edit a user message and regenerate from that point |

### Public Sharing

| Method | Endpoint           | Description                              |
| ------ | ------------------ | ---------------------------------------- |
| `GET`  | `/shared/<token>`  | Read-only view of a shared conversation  |

---

## Screenshots

| Preview | Description |
|---------|-------------|
| ![Landing](screenshots/1.png) | Landing page with quick-start suggestions |
| ![Chat](screenshots/2.png) | Active conversation view |
| ![Code blocks](screenshots/3.png) | Markdown and syntax-highlighted code |
| ![Rename](screenshots/4.png) | Rename a conversation inline |
| ![Archive](screenshots/5.png) | Archive conversations |
| ![Search](screenshots/6.png) | Search conversations in the sidebar |
| ![Edit](screenshots/7.png) | Edit user messages with regenerate support |

---

## Roadmap

- [ ] User authentication and profiles
- [ ] Streaming AI responses (SSE / WebSocket)
- [ ] Shared conversation frontend page (`/shared/:token`)
- [ ] Voice input and text-to-speech
- [ ] Cloud deployment (Docker, CI/CD)
- [ ] Multi-model support (OpenAI, Claude, etc.)
- [ ] Export conversations (PDF / Markdown)

---

## Author

**Thanishka Bandaru**  
B.Tech — Computer Science Engineering (AIML)

---

## License

This project is developed for learning and demonstration purposes.
```

---

### What changed vs. your current README

| Area | Update |
|------|--------|
| **Accuracy** | Documents pin, archive, rename, search, share, and message edit/regenerate — already in your code, not “future” items |
| **Structure** | Table of contents, tables, and clear sections for recruiters and contributors |
| **API docs** | Full endpoint list including `/share`, `/pin`, `/archive`, `/regenerate` |
| **Env vars** | Documents `FRONTEND_URL` for share links |
| **Ports** | Uses Vite’s default `5173` (your README said `3000`) |
| **Tone** | Professional and concise — suitable for GitHub and a portfolio |

### Optional polish before publishing

1. Replace `https://github.com/<your-username>/NeuraAI.git` with your real repo URL.
2. Add a **Live Demo** section if you deploy it.
3. Add a **Tech badges** row at the top, e.g. `![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)`.
4. Implement the `/shared/:token` React route if you want share links to work end-to-end (backend is ready; frontend route may still be missing).

I'm in **Ask mode**, so I can't write this file for you. Switch to **Agent mode** if you want me to create or replace `README.md` in your repo directly.