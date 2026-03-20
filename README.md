# TicketFlow

A role-based ticket management system built with Django.

## Tech Stack
- Python
- Django

## Setup
1. Create a virtual environment.
2. Install dependencies with `pip install -r requirements.txt`.
3. Copy `.env.example` to `.env` and adjust values for your machine.
4. Run migrations with `python3 manage.py migrate`.
5. Start the server with `python3 manage.py runserver`.

## Project Layout
- `config/settings/base.py` contains shared settings.
- `config/settings/local.py` contains local development defaults.
- `apps/` contains first-party Django apps.
- `templates/` stores shared project templates.
- `static/` stores versioned project assets.

## Development Conventions
- Keep new Django apps inside `apps/`.
- Put shared templates in `templates/` and app-specific templates inside each app when needed.
- Put shared static assets in `static/`.
- Configure local secrets and machine-specific values through environment variables in `.env`.

## Run
```bash
python3 manage.py runserver
```
