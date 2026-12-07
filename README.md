# FastAPI Tea API

A small learning project that demonstrates the core working of FastAPI by
providing a REST API for managing a list of teas.

The API is built with FastAPI and Pydantic. Tea records are stored in memory,
so the list is reset whenever the application restarts.

## What this project demonstrates

- Creating a FastAPI application with `FastAPI()`
- Declaring HTTP endpoints with `@app.get`, `@app.post`, `@app.put`, and
  `@app.delete`
- Defining URL paths and path parameters such as `/teas/{tea_id}`
- Validating request bodies with a Pydantic model
- Returning JSON responses from Python dictionaries and Pydantic objects
- Performing basic create, read, update, and delete (CRUD) operations
- Keeping shared application state in a Python list

## Tea model

Each tea sent to the API must contain:

| Field | Type | Example |
| --- | --- | --- |
| `id` | integer | `1` |
| `name` | string | `"Masala Chai"` |
| `origin` | string | `"India"` |

Example request body:

```json
{
  "id": 1,
  "name": "Masala Chai",
  "origin": "India"
}
```

## API endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/` | Return a welcome message |
| `GET` | `/teas` | List all teas |
| `POST` | `/teas` | Add a tea |
| `PUT` | `/teas/{tea_id}` | Replace a matching tea |
| `DELETE` | `/teas/{tea_id}` | Remove a matching tea |

Update and delete operations return `{"error": "Tea not found"}` when no tea
has the requested `tea_id`.

## Run locally

### 1. Create and activate a virtual environment

Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 2. Install dependencies

```powershell
python -m pip install -r requirements.txt
```

### 3. Start the server

```powershell
uvicorn main:app --reload
```

Open:

- API root: <http://127.0.0.1:8000/>
- Swagger UI: <http://127.0.0.1:8000/docs>
- Alternative API documentation: <http://127.0.0.1:8000/redoc>

The Swagger UI can be used to try every endpoint directly in the browser.

## Try the API

Create a tea:

```bash
curl -X POST "http://127.0.0.1:8000/teas" ^
  -H "Content-Type: application/json" ^
  -d "{\"id\":1,\"name\":\"Masala Chai\",\"origin\":\"India\"}"
```

PowerShell users can use `Invoke-RestMethod` instead:

```powershell
$tea = @{
    id = 1
    name = "Masala Chai"
    origin = "India"
}
Invoke-RestMethod -Method Post -Uri "http://127.0.0.1:8000/teas" `
  -ContentType "application/json" -Body ($tea | ConvertTo-Json)
```

List teas:

```bash
curl "http://127.0.0.1:8000/teas"
```

Update tea `1`:

```bash
curl -X PUT "http://127.0.0.1:8000/teas/1" ^
  -H "Content-Type: application/json" ^
  -d "{\"id\":1,\"name\":\"Kashmir Kahwa\",\"origin\":\"India\"}"
```

Delete tea `1`:

```bash
curl -X DELETE "http://127.0.0.1:8000/teas/1"
```

## How the code works

`main.py` creates one `FastAPI` application instance. A `Tea` Pydantic model
describes and validates the data accepted by the API. The `teas` list acts as a
temporary in-memory database.

FastAPI inspects each route function's parameters and annotations:

- `tea_id: int` identifies a path parameter and is validated as an integer.
- `tea: Tea` identifies an expected JSON request body and validates it against
  the `Tea` model.
- Python dictionaries and Pydantic objects are automatically serialized into
  JSON responses.

The route decorators connect an HTTP method and URL to a Python function.
When a request matches a route, FastAPI parses and validates the input, calls
the function, and sends its return value back as an HTTP response.

## Learning notes

- Restarting Uvicorn clears all created or updated teas.
- Duplicate IDs are allowed because there is no uniqueness check.
- A successful update replaces the entire matching tea object.
- This project does not currently use a database or an async ORM.
- The Dockerfile is present but empty, so Docker instructions are not included
  until it contains a working image definition.
