# TSP Solver

A minimal **Traveling Salesman Problem (TSP)** playground with a simple **web interface** and a **FastAPI backend**.  
You can place points on an interactive map, submit them to the backend, and receive a computed TSP route.

---

## Prerequisites
This project uses [uv](https://docs.astral.sh/uv/) for Python and dependency management.
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

## Run the Application

### 1) Install dependencies
```bash
uv sync
```
This creates a `.venv`, installs the Python version from `.python-version` if needed, and installs all dependencies (including dev tools) from `uv.lock`.
### 2) Start the backend
`uv run uvicorn app.main:app --reload`
### 3) Open the UI
Navigate to http://localhost:8000/
### API docs
OpenAPI / Swagger UI is available at: http://localhost:8000/docs

## Tests
To run the test suite: `uv run pytest`

To lint: `uv run flake8 app --max-line-length=127`

## Managing dependencies
- Add a runtime dependency: `uv add <package>`
- Add a dev dependency: `uv add --dev <package>`
