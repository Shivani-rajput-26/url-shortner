# URL Shortener API

## Project Overview

A basic URL Shortener API built using **FastAPI** and **PostgreSQL**.

The API accepts a long URL, generates a unique short code, stores the URL in PostgreSQL, and redirects the user to the original URL when the short URL is accessed.

## Tech Stack

* Python
* FastAPI
* PostgreSQL
* SQLAlchemy
* Uvicorn
* Pydantic

## API Endpoints

### 1. POST `/shorten`

Accepts a long URL and returns a shortened URL.

**Request:**

```json
{
  "original_url": "https://example.com"
}
```

**Response:**

```json
{
  "original_url": "https://example.com/",
  "short_code": "aB12xY",
  "short_url": "http://localhost:8000/aB12xY"
}
```

### 2. GET `/{short_code}`

Redirects the user to the original URL associated with the short code.

Example:

```text
GET http://localhost:8000/aB12xY
```

If the short code does not exist, the API returns a `404 Not Found` response.

## Database

PostgreSQL is used to store the shortened URLs.

The `urls` table contains:

* `id` – Primary key
* `original_url` – Original long URL
* `short_code` – Unique generated short code

## How to Run

### 1. Create a virtual environment

```bash
python -m venv .env
```

### 2. Activate the environment

**Windows PowerShell:**

```powershell
.env\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure PostgreSQL

Set the PostgreSQL `DATABASE_URL` as an environment variable.

Do not commit database credentials to the repository.

### 5. Start the API

```bash
uvicorn main:app --reload
```

The API will run at:

```text
http://127.0.0.1:8000
```

## API Documentation

FastAPI provides interactive API documentation at:

```text
http://127.0.0.1:8000/docs
```

The endpoints can be tested directly using Swagger UI.

## Project Structure

```text
URL-Shortner/
│
├── main.py
├── requirements.txt
├── README.md
```

## Notes

* Short codes are generated randomly.
* Duplicate original URLs return the existing short URL.
* PostgreSQL is used for persistent storage.
* Database credentials should be kept private.