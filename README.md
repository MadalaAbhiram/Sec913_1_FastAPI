# FastAPI Practice Project

This repository contains small Python practice scripts and FastAPI examples that use PostgreSQL with SQLAlchemy.

## Files

- `main.py` - FastAPI signup and login API for a student portal database.
- `userauth.py` - FastAPI user authentication API with starter users, product and welcome routes.
- `sec913py1.py`, `sec913py2.py`, `py1.py` - Basic Python practice scripts.

## Requirements

- Python 3.10+
- PostgreSQL
- Python packages:
  - `fastapi`
  - `uvicorn`
  - `pydantic`
  - `sqlalchemy`
  - `psycopg2`

Install dependencies:

```bash
pip install fastapi uvicorn pydantic sqlalchemy psycopg2
```

## Database

`main.py` connects to:

```text
postgresql+psycopg2://postgres:admin123@localhost:5432/studentportal
```

`userauth.py` uses the `DATABASE_URL` environment variable if available, otherwise it connects to:

```text
postgresql://postgres:admin123@localhost:5432/taskhub1
```

Create the required PostgreSQL database before running the API. SQLAlchemy creates the tables automatically when the app starts.

## Run The APIs

Run the student portal API:

```bash
uvicorn main:app --reload
```

Run the user auth API:

```bash
uvicorn userauth:app --reload
```

After starting either API, open:

```text
http://127.0.0.1:8000/docs
```

## Main API Endpoints

### `main.py`

- `POST /signup` - Register a user with `fullname`, `mobile`, `email`, and `password`.
- `POST /login` - Log in with `email` and `password`.

Example signup body:

```json
{
  "fullname": "Test User",
  "mobile": "9999999999",
  "email": "test@example.com",
  "password": "test123"
}
```

### `userauth.py`

- `GET /product` - Returns sample product data.
- `GET /welcome` - Returns a welcome message.
- `POST /login` - Logs in with `username` and `password`.
- `POST /add_user` - Adds a new user with `username`, `password`, `role`, and `pending_task`.

Default users created by `userauth.py`:

| Username | Password | Role |
| --- | --- | --- |
| `admin` | `admin123` | `1` |
| `student` | `student123` | `2` |
| `staff` | `staff123` | `3` |

## Notes

The current code stores passwords as plain text and allows all CORS origins. That is acceptable for local practice, but production apps should use password hashing, stricter CORS settings, and secrets stored outside the source code.
