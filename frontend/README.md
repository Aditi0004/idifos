A full-stack application with FastAPI backend and React frontend for managing status checks.

## Features

- Create and view status checks
- RESTful API with FastAPI
- React frontend with Tailwind CSS
- MongoDB database integration

## Tech Stack

**Backend:**
- FastAPI
- MongoDB (Motor async driver)
- Python 3.8+

**Frontend:**
- React 18
- Tailwind CSS
- Craco

## Prerequisites

- Python 3.8 or higher
- Node.js 16 or higher
- MongoDB installed and running
- npm or yarn

## Installation

### 1. Clone the repository
``````bash
git clone https://github.com/Aditi0004/idifos.git
cd idifos
``````

### 2. Backend Setup
``````bash
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment (Windows)
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
``````

### 3. Frontend Setup
``````bash
cd frontend

# Install dependencies
npm install
``````

### 4. Environment Configuration

**Backend** (backend/.env):
``````
MONGO_URL=mongodb://localhost:27017
DB_NAME=test_database
CORS_ORIGINS=*
``````

**Frontend** (frontend/.env):
``````
REACT_APP_API_URL=http://localhost:8000
``````

## Running the Application

### Start MongoDB

Make sure MongoDB is running on your machine.

### Start Backend Server
``````bash
cd backend
# Activate virtual environment
venv\Scripts\activate
# Start server
uvicorn server:app --reload --host 0.0.0.0 --port 8000
``````

Backend will be available at: http://localhost:8000
API docs at: http://localhost:8000/docs

### Start Frontend Development Server

Open a new terminal:
``````bash
cd frontend
npm start
``````

Frontend will be available at: http://localhost:3000

## API Endpoints

- **GET /api/** - Returns welcome message
- **POST /api/status** - Create a new status check
  - Body: ``{ "client_name": "string" }``
- **GET /api/status** - Get all status checks

## Project Structure
``````
idifos/
├── backend/
│   ├── .env
│   ├── requirements.txt
│   └── server.py
├── frontend/
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── App.js
│   │   ├── index.js
│   │   └── index.css
│   ├── .env
│   ├── package.json
│   └── tailwind.config.js
├── .gitignore
└── README.md
``````

## License
