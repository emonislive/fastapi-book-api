# Books API

A simple REST API for managing a book collection, built with **FastAPI** and **Pydantic**.

## Features

- Retrieve all books or filter by rating / publication date
- Fetch a single book by ID
- Create, update, and delete books
- Input validation via Pydantic models
- Auto-incrementing book IDs on creation

## Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/books` | Get all books |
| GET | `/books/{book_id}` | Get a book by ID |
| GET | `/books/?book_rating={n}` | Filter books by rating (1–5) |
| GET | `/books/publish/?published_date={year}` | Filter books by publication year |
| POST | `/create-book` | Create a new book |
| PUT | `/books/update_book` | Update an existing book |
| DELETE | `/books/{book_id}` | Delete a book by ID |

## Getting Started

**Create and activate a conda environment:**
```bash
conda create -n books-api python=3.13
conda activate books-api
```

**Install dependencies:**
```bash
pip install fastapi uvicorn
```

**Run the server:**
```bash
uvicorn books:app --reload
```

**Explore the API:**  
Visit `http://127.0.0.1:8000/docs` for the interactive Swagger UI.  
Visit `http://127.0.0.1:8000/redoc` for the ReDoc documentation.

## Book Schema

| Field | Type | Constraints |
|-------|------|-------------|
| `title` | string | min 3 chars |
| `author` | string | min 1 char |
| `description` | string | 1–100 chars |
| `rating` | int | 0–5 |
| `published_date` | int | 2000–2030 |
