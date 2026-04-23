# 🧑‍💻 Job Portfolio Application

## 📌 Project Overview

The **Job Portfolio Application** is a full-stack web application that allows users to create, update, and manage their professional job portfolios.

Users will be able to:

* Create a professional portfolio
* Add skills, projects, education, and experience
* Update portfolio details
* Delete portfolio records
* View portfolio information
* Render portfolio pages using React UI

This project is designed to demonstrate:

* Flask REST API development
* Backend modular architecture
* Frontend integration using React
* Professional project structuring

---

# 🎯 Project Goals

The main objectives of this project are:

* Learn Flask REST API development step-by-step
* Build backend using modular architecture
* Implement CRUD operations
* Connect Flask backend with React frontend
* Build a real-world portfolio management system
* Follow industry-standard folder structure
* Maintain project documentation using README

---

# 🏗️ Project Architecture

This project follows a **Frontend–Backend separation architecture**.

```text
PROJECTS/
│
├── backend/              # Flask REST API
│
├── frontend/             # React Frontend (planned)
│
├── run.py                # Backend Runner
│
└── README.md             # Project Documentation
```

---

# ⚙️ Backend Architecture (Implemented)

We have created a **modular Flask backend structure** to separate responsibilities and improve maintainability.

```text
backend/
│
├── app.py                # Flask App Initialization
├── config.py             # Configuration file (future use)
├── requirements.txt      # Project dependencies
├── __init__.py           # Makes backend a Python package
│
├── routes/               # API Routes Layer
│   ├── portfolio_routes.py
│   └── __init__.py
│
├── models/               # Data Handling Layer
│   ├── portfolio_model.py
│   └── __init__.py
│
├── utils/                # Utility Functions
│   ├── id_generator.py
│   └── __init__.py
```

---

# 📌 Why We Created This Structure

This structure follows **industry best practices**.

Each folder has a clear purpose:

## `app.py`

Purpose:

* Initializes Flask application
* Enables CORS
* Registers API routes
* Defines health check route

Why needed:

This file acts as the **central backend initializer**.

---

## `routes/`

Contains:

```text
portfolio_routes.py
```

Purpose:

* Defines API endpoints
* Handles HTTP requests
* Connects frontend to backend logic

Why needed:

Separates **API layer from business logic**.

---

## `models/`

Contains:

```text
portfolio_model.py
```

Purpose:

* Handles data storage
* Manages portfolio records
* Performs CRUD operations

Why needed:

Separates **data logic from routes**.

---

## `utils/`

Contains:

```text
id_generator.py
```

Purpose:

* Generate unique portfolio IDs
* Provide reusable helper functions

Why needed:

Keeps reusable logic separate.

---

## `config.py`

Purpose:

* Store application configuration
* Database settings (future)
* Environment variables

Why needed:

Central place for settings.

---

## `requirements.txt`

Purpose:

* Stores Python dependencies

Current Dependencies:

```text
Flask
Flask-Cors
```

Why needed:

Allows environment replication.

---

## `run.py`

Purpose:

* Starts Flask server
* Entry point of backend

Why needed:

Keeps application startup separate from app logic.

---

# 🧾 Portfolio Data Structure (Planned)

Each portfolio will contain:

```json
{
  "id": 1,
  "name": "User Name",
  "title": "Job Title",

  "skills": [
    "Python",
    "Flask",
    "React"
  ],

  "projects": [
    {
      "project_name": "Project Name",
      "description": "Project description"
    }
  ],

  "experience": 2,

  "education": "Degree Name"
}
```

---

# 🔌 Implemented API Endpoints (Current)

These APIs are already implemented.

| Method | Endpoint     | Description          |
| ------ | ------------ | -------------------- |
| GET    | /            | Health Check         |
| GET    | /portfolios/ | Test Portfolio Route |

---

# 🔌 Planned API Endpoints

Upcoming APIs:

| Method | Endpoint         | Description          |
| ------ | ---------------- | -------------------- |
| GET    | /portfolios      | Get all portfolios   |
| GET    | /portfolios/<id> | Get single portfolio |
| POST   | /portfolios      | Create portfolio     |
| PUT    | /portfolios/<id> | Update portfolio     |
| DELETE | /portfolios/<id> | Delete portfolio     |

---

# 🧪 API Testing

APIs will be tested using:

* Browser (Health Check)
* Postman (All CRUD APIs)
* React UI (Later Phase)

---

# 🛠️ Technology Stack

## Backend

* Python
* Flask
* Flask-CORS

## Frontend (Planned)

* React
* Axios

## Tools

* Postman
* Git
* VS Code

---

# 📅 Development Phases

---

## ✅ Phase 1 — Backend Setup (Completed)

Completed Tasks:

✔ Created backend folder structure
✔ Added modular architecture
✔ Created Flask app factory
✔ Implemented blueprint routing
✔ Added health check route
✔ Created run.py entry point
✔ Configured Python packages
✔ Installed Flask dependencies

Status:

✅ Completed

---

## 🔄 Phase 2 — Portfolio CRUD APIs (Next)

Upcoming Tasks:

* Create Portfolio Model
* Implement in-memory storage
* Generate unique IDs
* Create POST API
* Create GET APIs
* Create PUT API
* Create DELETE API

Status:

⏳ Starting Next

---

## ⏳ Phase 3 — Validation & Error Handling

Future Tasks:

* Input validation
* Proper HTTP status codes
* Exception handling

Status:

⏳ Not Started

---

## ⏳ Phase 4 — Database Integration

Future Tasks:

* Replace in-memory storage
* Use SQLite database

Status:

⏳ Not Started

---

## ⏳ Phase 5 — React Frontend

Future Tasks:

* Create React UI
* Connect APIs
* Display portfolio page

Status:

⏳ Not Started

---

# 📌 Development Rules

During development:

* Every new feature must update README
* Every API must be documented
* Folder changes must be recorded
* New dependencies must be added
* Testing steps must be written

---

# 📄 Version History

## Version 1.1 — Backend Structure Created

Updates:

* Backend modular architecture created
* Flask project initialized
* Routes folder created
* Models folder created
* Utils folder created
* Blueprint routing added
* Health API planned
* run.py entry point created

---

# 👩‍💻 Author

Project created as part of learning:

**Flask REST APIs and Full-Stack Development**

---

# 🚀 Next Step

Next development step:

**Implement Portfolio Model (In-Memory Database)**

Inside:

```text
backend/models/portfolio_model.py
```
