# Task Tracker API

A simple full-stack application to track tasks, built with Django (Backend) and Vanilla JS (Frontend).

## Prerequisites
* Python 3.8+
* PostgreSQL (or SQLite for dev)

## Setup Instructions

1. **Clone and Setup Environment**

   bash
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt

2. *** Runing the Backend ***

Bash
python manage.py runserver

The API will run at: http://127.0.0.1:8000/api/tasks/

3. *** Runing the Frontend ***

Simply open the index.html file in any web browser.

4. *** API Endpoints ***

GET /api/tasks/ - List all tasks

POST /api/tasks/ - Create a new task (JSON: {"title": "My Task"})

PUT /api/tasks/<id>/ - Update task status (JSON: {"completed": true})