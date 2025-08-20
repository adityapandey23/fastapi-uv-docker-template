
# FastAPI + uv + Docker Template

>This repository provides a production-ready template for deploying FastAPI applications using [uv](https://github.com/astral-sh/uv) as the Python package manager, all containerized with Docker.

## Features

- ⚡ **FastAPI**: Modern, fast (high-performance) web framework for building APIs with Python 3.7+.
- 🚀 **uv**: Ultra-fast Python package manager for dependency management and reproducible builds.
- 🐳 **Docker**: Containerized deployment for consistency across environments.

---

## Getting Started

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed on your system
- (Optional) [uv](https://github.com/astral-sh/uv) installed locally for development

### Quick Start

1. **Clone the repository:**
	```sh
	git clone https://github.com/your-username/fastapi-uv-docker-template.git
	cd fastapi-uv-docker-template
	```

2. **Build and run with Docker Compose:**
	```sh
	docker-compose up --build
	```
	The API will be available at [http://localhost:8000](http://localhost:8000)

---

## Project Structure

```
├── app/
│   └── server.py         # Main FastAPI application
├── main.py               # Entrypoint (if needed)
├── Dockerfile            # Docker build instructions
├── docker-compose.yaml   # Docker Compose config
├── pyproject.toml        # Project metadata and dependencies (managed by uv)
├── uv.lock               # uv lockfile for reproducible installs
└── README.md             # Project documentation
```

---

## Development

### Install dependencies (with uv)

```sh
uv pip install -r requirements.txt  # or use pyproject.toml if configured
```

Or, to install all dependencies and sync the lockfile:

```sh
uv sync
```

### Run locally

```sh
uv pip install -e .
uvicorn app.server:app --reload
```

---

## API Docs

Once running, access the interactive API docs at:
- Swagger UI: [http://localhost:8000/docs](http://localhost:8000/docs)
- ReDoc: [http://localhost:8000/redoc](http://localhost:8000/redoc)

---

## Customization

- Add your FastAPI routes in `app/server.py` or split into modules as needed.
- Update dependencies in `pyproject.toml` and run `uv sync` to update `uv.lock`.

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
