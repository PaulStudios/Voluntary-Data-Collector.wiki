# Voluntary Data Tracker API Documentation

Welcome to the documentation for the Voluntary Data Tracker API. This documentation provides detailed information on how to use the API, including endpoints, usage examples, and other relevant details.

## Table of Contents

1. [Overview](#overview)
2. [Installation](#installation)
3. [Configuration](#configuration)
4. [Authentication Endpoints](#authentication-endpoints)
5. [Admin Endpoints](#admin-endpoints)
6. [Project Endpoints](#project-endpoints)
7. [User Data Endpoints](#user-data-endpoints)
8. [Usage Examples](#usage-examples)
9. [Templates and Static Files](#templates-and-static-files)
10. [Logging and Middleware](#logging-and-middleware)
11. [Contributing](#contributing)
12. [License](#license)
13. [Contact](#contact)

## Overview

The Voluntary Data Tracker API is a FastAPI-based application for managing projects and user data. It provides endpoints for user authentication, project management, and data uploads, using SQLAlchemy for database operations and Jinja2 for templating.

## Installation

1. **Clone the repository**:

    ```bash
    git clone https://github.com/PaulStudios/voluntary-data-tracker-api.git
    cd voluntary-data-tracker-api
    ```

2. **Create and activate a virtual environment**:

    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    ```

3. **Install the dependencies**:

    ```bash
    pip install -r requirements.txt
    ```

4. **Run the application**:

    ```bash
    uvicorn main:app --reload
    ```

5. **Access the application**:
    Open your web browser and go to [http://localhost:8000](http://localhost:8000)

## Configuration

Create a `.env` file in the project root with the following contents:

```env
DATABASE_URL=sqlite:///./test.db
SECRET_KEY=your_secret_key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

## Authentication Endpoints

### `POST /token`

Authenticate a user and return access and refresh tokens.

**Request:**

```json
{
    "username": "string",
    "password": "string"
}
```

**Response:**

```json
{
    "access_token": "string",
    "token_type": "bearer",
    "refresh_token": "string"
}
```

### `POST /refresh`

Refresh the access token using the refresh token.

**Request:**

```json
{
    "refresh_token": "string"
}
```

**Response:**

```json
{
    "access_token": "string",
    "token_type": "bearer"
}
```

## Admin Endpoints

### `POST /admin/users/`

Create a new user. Admin-only route.

**Request:**

```json
{
    "username": "string",
    "password": "string",
    "email": "string",
    "full_name": "string",
    "is_admin": true
}
```

**Response:**

```json
{
    "username": "string",
    "email": "string",
    "full_name": "string",
    "is_admin": true
}
```

### `DELETE /admin/users/{username}`

Delete a user by username. Admin-only route.

**Response:**

```json
{
    "message": "User {username} deleted successfully"
}
```

## Project Endpoints

### `GET /project/`

Retrieve and render a list of all projects.

**Response:**

HTML page listing all projects.

### `POST /project/`

Create a new project.

**Request:**

```json
{
    "project_name": "string",
    "project_description": "string"
}
```

**Response:**

```json
{
    "id": 123456,
    "project_name": "string",
    "project_description": "string"
}
```

### `GET /project/{project_id}`

Retrieve data for a specific project.

**Response:**

```json
{
    "id": 123456,
    "project_name": "string",
    "project_description": "string"
}
```

## User Data Endpoints

### `GET /project/{project_id}/user_data/{user_id}`

Retrieve user data for a specific project and user. Optionally filter by upload ID.

**Response:**

```json
{
    "data": [
        {
            "user_id": 1,
            "project_id": 123456,
            "data_id": "string",
            "longitude": "string",
            "latitude": "string",
            "timestamp": "string",
            "upload_id": "string"
        }
    ]
}
```

### `POST /project/{project_id}/user_data`

Upload user data to a specific project.

**Request:**

```json
{
    "user_id": 1,
    "upload_id": "string",
    "user_data": {
        "entries": [
            {
                "longitude": "string",
                "latitude": "string",
                "timestamp": "string"
            }
        ]
    }
}
```

**Response:**

```json
{
    "message": "User data uploaded successfully"
}
```

## Usage Examples

### Example 1: User Login

**Request:**

```bash
curl -X POST "http://localhost:8000/token" -H "Content-Type: application/x-www-form-urlencoded" -d "username=user1&password=pass123"
```

**Response:**

```json
{
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "token_type": "bearer",
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Example 2: Create a New Project

**Request:**

```bash
curl -X POST "http://localhost:8000/project/" -H "Content-Type: application/x-www-form-urlencoded" -d "project_name=Project1&project_description=Description1"
```

**Response:**

```json
{
    "id": 123456,
    "project_name": "Project1",
    "project_description": "Description1"
}
```

### Example 3: Upload User Data

**Request:**

```bash
curl -X POST "http://localhost:8000/project/123456/user_data" -H "Content-Type: application/json" -d '{
    "user_id": 1,
    "upload_id": "upload123",
    "user_data": {
        "entries": [
            {
                "longitude": "12.34",
                "latitude": "56.78",
                "timestamp": "2024-07-06T12:34:56"
            }
        ]
    }
}'
```

**Response:**

```json
{
    "message": "User data uploaded successfully"
}
```

## Templates and Static Files

### Templates

The application uses Jinja2 templates for rendering HTML responses. Templates are located in the `templates` directory.

### Static Files

Static files are served from the `static` directory. These can include CSS, JavaScript, images, and other static assets.

## Logging and Middleware

### Logging

Logging is configured at the `INFO` level. Logs are output to the console and provide information about requests and significant actions within the application.

### Middleware

A middleware is included for logging each HTTP request and response status.

## Contributing

Contributions are welcome! Please create a pull request or open an issue to discuss changes.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.

## Contact

- **PaulStudios [HilFing]**
  - **GitHub**: [PaulStudios](https://github.com/PaulStudios)
  - **Email**: paulstudiosofficial@gmail.com

---

Feel free to reach out for any queries or support!