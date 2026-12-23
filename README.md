# QuietPlace

Keep a reading log and personal journal in one web application.

## Data and approach

Django models store [books, reviews and quotes](books/models.py) and [journal entries](journal/models.py). Account forms handle registration and login. Local development starts with SQLite and user-entered records.

## Try the workflow

Register at `/register/`, add a book at `/books/` and write an entry at `/journal/`. Check that the saved records appear in their list views. This is a manual smoke test.

## Run locally

Use a virtual environment with Python 3.12 and no external database configuration. The following commands generate a local session key and enable development mode for this shell.

```bash
python -m pip install -r requirements.txt
export SECRET_KEY="$(python -c 'import secrets; print(secrets.token_urlsafe(50))')"
export DEBUG=True
python manage.py migrate
python manage.py runserver
```

Open http://127.0.0.1:8000/register/. Use separate environment settings and a persistent private key for deployment.
