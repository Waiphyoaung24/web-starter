## web-starter

### Quick Start (Python Backend)

#### 1. Setup & Installation

```bash
python -m venv venv
# On macOS / Linux
source venv/bin/activate
# On Windows
venv\Scripts\activate

pip install -r requirements.txt
pip install -e .
```

#### 2. Environment Configuration

- Copy `.env.example` to `.env`.
- Fill in required environment variables (for example: database URL, secret keys, debug flag).

#### 3. Development Workflow

- **Format & lint**

```bash
black .
isort .
flake8 .
```

- **Type checking**

```bash
mypy src/
```

- **Run tests**

```bash
pytest
# with coverage
pytest --cov=src --cov-report=html
```

#### 4. Run the Application

```bash
flask run
```

- For database changes:

```bash
flask db migrate   # create migration from model changes
flask db upgrade   # apply migrations
```

#### 5. Contribution Basics

- Follow **PEP 8**; use **Black** (88-char line limit) and **isort**.
- Use **type hints** on all function parameters and return values.
- Write **Google-style docstrings** for public functions and classes.
- Aim for **~90% test coverage** on new code, including edge cases and error handling.