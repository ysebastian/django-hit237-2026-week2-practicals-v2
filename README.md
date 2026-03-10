# django-hit237-2026-week2-practicals-v2
HIT237 Week 2 pratical sessions

## Installation (Windows)

1. Create a virtual environment:

	```powershell
	python -m venv .venv
	```

2. Activate the virtual environment (PowerShell):

	```powershell
	.\.venv\Scripts\Activate.ps1
	```

3. Upgrade pip and install dependencies:

	```powershell
	python -m pip install --upgrade pip
	pip install -r requirements.txt
	```

4. Apply migrations and run the development server:

	```powershell
	python manage.py migrate
	python manage.py runserver
	```

Notes:
- The project is named `project_blog` and no apps were created by default.
- The database used is SQLite and will be created as `db.sqlite3` in the repo root.

