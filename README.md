# Task Management App

A RESTful Task Management API built using **FastAPI, Python, SQLAlchemy, and PostgreSQL**. This application allows users to register, log in securely, and manage their personal tasks through authenticated API endpoints.

## Features

### User Management
- User registration with input validation.
- Secure password hashing using `pwdlib`.
- User login and authentication.
- JWT-based authentication.
- JWT token verification.
- Registration confirmation email.

### Task Management
- Create new tasks.
- Retrieve all tasks belonging to the authenticated user.
- Retrieve an individual task by ID.
- Update existing tasks.
- Delete tasks.
- Associate tasks with their respective users.
- Restrict unauthorized task modifications and deletions.

## Technology Stack

- **Language:** Python
- **Framework:** FastAPI
- **Database:** PostgreSQL
- **ORM:** SQLAlchemy
- **Authentication:** JWT (PyJWT)
- **Password Hashing:** pwdlib
- **Database Migrations:** Alembic
- **Email Integration:** FastAPI-Mail
- **Server:** Uvicorn
- **Data Validation:** Pydantic

## Project Structure

```text
Task_management_app/
│
├── migrations/
│   └── versions/
│
├── src/
│   ├── tasks/
│   │   ├── controller.py
│   │   ├── router.py
│   │   ├── models.py
│   │   └── dtos.py
│   │
│   ├── user/
│   │   ├── controller.py
│   │   ├── router.py
│   │   ├── models.py
│   │   └── dtos.py
│   │
│   └── utils/
│       ├── db.py
│       ├── settings.py
│       ├── helpers.py
│       └── mail.py
│
├── main.py
├── alembic.ini
├── requirements.txt
├── .env.example
└── .gitignore
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/rishupandey612/task-management-app.git
```

### 2. Navigate to the project directory

```bash
cd task-management-app
```

### 3. Create a virtual environment

```bash
python -m venv env
```

### 4. Activate the virtual environment

Windows PowerShell:

```powershell
.\env\Scripts\Activate.ps1
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure environment variables

Create a `.env` file in the project root using `.env.example` as a reference.

Configure the required database and authentication settings:

```env
DB_CONNECTION=your_database_connection_string
SECRET_KEY=your_secret_key
ALGORITHM=HS256
EXP_TIME=30
```

Configure email credentials according to the email settings used by the application.

**Note:** Never commit your actual `.env` file or credentials to GitHub.

### 7. Run the application

```bash
uvicorn main:app --reload
```

The application will be available at:

```text
http://127.0.0.1:8000
```

## API Documentation

FastAPI provides interactive API documentation.

Open the following URL after starting the application:

```text
http://127.0.0.1:8000/docs
```

## API Endpoints

### User APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/user/register` | Register a new user |
| POST | `/user/login` | Authenticate a user and generate JWT |
| GET | `/user/is_auth` | Verify user authentication |

### Task APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/tasks/create` | Create a task |
| GET | `/tasks/all_tasks` | Retrieve all user tasks |
| GET | `/tasks/one_task/{task_id}` | Retrieve a specific task |
| PUT | `/tasks/update_task/{task_id}` | Update a task |
| DELETE | `/tasks/delete_task/{task_id}` | Delete a task |

## Database Migrations

The project uses Alembic to manage database schema migrations.

To apply existing migrations:

```bash
alembic upgrade head
```

## Authentication

The application uses JWT-based authentication to secure task-related operations.

Passwords are hashed before being stored in the database. After successful login, the application generates a JWT token that is used to authenticate protected API requests.

## Author

**Rishu Pandey**

GitHub: https://github.com/rishupandey612