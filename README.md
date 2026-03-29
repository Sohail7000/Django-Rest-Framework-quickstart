# Django Rest Framework Quickstart

A quickstart project demonstrating Django Rest Framework (DRF) capabilities with user and group management APIs.

## Features

- RESTful API endpoints for User and Group management
- Token-based authentication
- Browsable API interface
- Hyperlinked serializers for easy API navigation
- Built with Django 6.0 and Django Rest Framework

## API Endpoints

- `GET /users/` - List all users
- `POST /users/` - Create a new user
- `GET /users/{id}/` - Retrieve a specific user
- `PUT /users/{id}/` - Update a user
- `PATCH /users/{id}/` - Partially update a user
- `DELETE /users/{id}/` - Delete a user
- `GET /groups/` - List all groups
- `POST /groups/` - Create a new group
- `GET /groups/{id}/` - Retrieve a specific group
- `PUT /groups/{id}/` - Update a group
- `PATCH /groups/{id}/` - Partially update a group
- `DELETE /groups/{id}/` - Delete a group
- `GET /api-auth/` - Login/logout for browsable API

## Prerequisites

- Python 3.8+
- pip
- virtualenv (recommended)

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd "Django Rest Framework quickstart"
```

2. Create and activate a virtual environment:
```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install django djangorestframework
```

4. Run migrations:
```bash
python manage.py migrate
```

5. Create a superuser for API access:
```bash
python manage.py createsuperuser
```

## Usage

1. Start the development server:
```bash
python manage.py runserver
```

2. Access the API:
   - Browsable API: http://127.0.0.1:8000/
   - Users endpoint: http://127.0.0.1:8000/users/
   - Groups endpoint: http://127.0.0.1:8000/groups/

3. Authenticate:
   - Visit http://127.0.0.1:8000/api-auth/login/ to log in
   - Use the superuser credentials created earlier
   - All API endpoints require authentication

## Project Structure

```
Django Rest Framework quickstart/
├── manage.py                 # Django management script
├── db.sqlite3               # SQLite database
├── tutorial/                # Main project directory
│   ├── __init__.py
│   ├── settings.py          # Project settings
│   ├── urls.py              # URL routing
│   ├── wsgi.py              # WSGI configuration
│   ├── asgi.py              # ASGI configuration
│   └── quickstart/          # App directory
│       ├── __init__.py
│       ├── admin.py
│       ├── apps.py
│       ├── models.py
│       ├── serializers.py   # DRF serializers
│       ├── views.py         # API viewsets
│       ├── tests.py
│       └── migrations/
└── .venv/                   # Virtual environment
```

## API Examples

### List all users (authenticated)
```bash
curl -H "Authorization: Token <your-token>" http://127.0.0.1:8000/users/
```

### Create a new user (authenticated)
```bash
curl -X POST -H "Authorization: Token <your-token>" \
  -H "Content-Type: application/json" \
  -d '{"username": "newuser", "email": "user@example.com"}' \
  http://127.0.0.1:8000/users/
```

## Authentication

This project uses Django Rest Framework's built-in authentication. All API endpoints require authentication using `permissions.IsAuthenticated`. You can:

1. Use session authentication via the browsable API
2. Implement token authentication for programmatic access
3. Use basic authentication for testing

## Development

### Running tests
```bash
python manage.py test
```

### Creating migrations
```bash
python manage.py makemigrations
python manage.py migrate
```

## Technologies Used

- Django 6.0
- Django Rest Framework
- SQLite (default database)

## License

This is a quickstart/tutorial project for learning Django Rest Framework.
