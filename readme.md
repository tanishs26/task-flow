# TaskFlow API

A REST API for task management built with FastAPI and SQLite.

## Features

- User registration and login with JWT authentication
- Password hashing with bcrypt
- Full CRUD for tasks (create, read, update, delete)
- Protected routes — each user sees only their own tasks

## Tech Stack

Python, FastAPI, SQLite, JWT, bcrypt

## Setup

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

Visit `http://127.0.0.1:8000/docs` to test the API.
