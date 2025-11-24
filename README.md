# idifos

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
```bash
git clone https://github.com/Aditi0004/idifos.git
cd idifos
```

### 2. Backend Setup
```bash
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment (Windows)
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### 3. Frontend Setup
```bash
cd frontend

# Install dependencies
npm install
```

## Running the Application

### Start MongoDB
Make sure MongoDB is running on your machine.

### Start Backend Server (Terminal 1)
```bash
cd backend
venv\Scripts\activate
uvicorn server:app --reload --host 0.0.0.0 --port 8000
```

Backend available at: **http://localhost:8000**  
API docs at: **http://localhost:8000/docs**

### Start Frontend (Terminal 2)
```bash
cd frontend
npm start
```

Frontend available at: **http://localhost:3000**

## API Endpoints

- **GET /api/** - Welcome message
- **POST /api/status** - Create status check
  - Body: `{ "client_name": "string" }`
- **GET /api/status** - Get all status checks

## Quick Start
```bash
# Terminal 1 - Backend
cd backend
venv\Scripts\activate
uvicorn server:app --reload

# Terminal 2 - Frontend  
cd frontend
npm start
```

## License

MIT
