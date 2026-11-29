# AI-Powered Chatbot – NeuraAI

## Project Overview
NeuraAI is a web-based conversational chatbot developed using Python and React.js. It provides responses to selected user queries through a simple and interactive chat interface. The application uses a Flask backend, SQLite database, and a local predefined response library.

## Features
- Interactive and responsive chatbot interface.
- Send messages and receive predefined responses.
- Conversation history management.
- SQLite-based conversation data storage.
- Support for selected topics such as Python and Machine Learning.
- Simple and user-friendly interface.

## Technologies Used

**Frontend**
- React.js
- Vite
- HTML5
- CSS3
- JavaScript
- Tailwind CSS

**Backend**
- Python
- Flask
- Flask-CORS

**Database**
- SQLite

## Project Structure

```text
AI-Chatbot/
│
├── backend/
│   ├── app.py
│   ├── routes/
│   ├── services/
│   ├── database/
│   └── requirements.txt
│
└── frontend/
    ├── src/
    ├── public/
    ├── package.json
    └── index.html
```

## Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/madupuaparna/AI-Chatbot.git
cd AI-Chatbot
```

### 2. Run the Backend

```bash
cd backend
python -m venv venv
```

Activate the virtual environment on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the Flask server:

```bash
python app.py
```

Backend URL: `http://127.0.0.1:5000`

### 3. Run the Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL displayed by Vite in your browser.

## Working Method
1. The user enters a message through the chatbot interface.
2. The frontend sends the request to the Flask backend.
3. The backend processes the query using predefined response rules.
4. The generated response is returned to the frontend.
5. Conversation-related information is maintained using SQLite.

## Future Enhancements
- Integration with a generative AI language model.
- Support for additional topics and queries.
- Improved contextual understanding.
- Enhanced response personalization.

## Note
The current implementation uses a local predefined response library and does not require a Gemini API key.

## Author
Developed as part of the Python Developer Internship at Codec Technologies.
