# AI Software Engineer Assignment (Python)

This repository contains my submission for the AI Software Engineer Python assignment.

The goal of the assignment is to identify and fix a bug in an existing codebase, add focused test coverage, and ensure the project runs reliably in a clean, CI-style environment using Docker.

---

## Project Structure

```
.
├── app/              # Application source code
├── tests/            # Test suite (pytest)
├── Dockerfile        # Docker configuration to run tests
├── requirements.txt  # Pinned dependencies
├── README.md
├── Explanation.md    # Bug analysis and fix explanation
└── .gitignore
```

---

## Running Tests Locally

### 1) Create a virtual environment (optional but recommended)

```bash
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
```

### 2) Install dependencies

```bash
pip install -r requirements.txt
```

### 3) Run the test suite

```bash
pytest -v
```

---

## Running Tests with Docker

### 1) Build the Docker image

```bash
docker build -t eskalate-ai-python-assignment .
```

### 2) Run the container

```bash
docker run --rm eskalate-ai-python-assignment
```

The container runs the test suite automatically using `pytest -v`.
