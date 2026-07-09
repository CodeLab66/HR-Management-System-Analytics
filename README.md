# HR Management System & Analytics Dashboard

Fresh Django rebuild for an enterprise HR management system and analytics dashboard.

## Module 0

This module creates the project foundation only:

- Django project configuration
- `core` app with a simple home page
- Root templates folder
- Static CSS and JavaScript folders
- Media file settings for future uploads
- SQLite database for local development

Business modules, authentication, dashboards, reports, and role-based access control are intentionally left for later modules.

## Local Setup

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open:

- Home: http://127.0.0.1:8000/
- Admin: http://127.0.0.1:8000/admin/
