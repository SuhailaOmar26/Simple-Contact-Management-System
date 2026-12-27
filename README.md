# Simple Contact Management System

A responsive, private contact manager built with Python and Django. It uses SQLite by default and does not use Java or JavaScript.

## Features
- Register, log in and log out
- Dashboard with contact totals and recent contacts
- Add, view, search, edit and delete contacts
- Each account can access only its own contacts
- Responsive HTML/CSS interface
- Basic SEO metadata and `robots.txt`

## Run locally

1. Install Python 3.10 or newer.
2. Open a terminal in this project folder.
3. Create and activate a virtual environment (recommended):
   - Windows: `py -m venv .venv` then `.venv\\Scripts\\activate`
   - macOS/Linux: `python3 -m venv .venv` then `source .venv/bin/activate`
4. Install dependencies: `pip install -r requirements.txt`
5. Create the database: `python manage.py migrate`
6. Start the website: `python manage.py runserver`
7. Open http://127.0.0.1:8000/

## Important before online hosting

This project is ready for local development. To publish it safely, choose a Django-compatible host (for example, Render or PythonAnywhere), configure its PostgreSQL or persistent SQLite storage, set a strong `SECRET_KEY`, set `DEBUG=False`, add your real domain to `ALLOWED_HOSTS`, configure HTTPS, and run migrations during deployment. Do not use the development server for a public production website.

The default settings are intentionally for local development. A public deployment needs production settings and persistent database storage. SQLite can be used for a small single-instance deployment if the host provides a persistent disk; PostgreSQL is usually a better production choice.

## Google Search / SEO

The templates include page titles, descriptions and basic semantic HTML. After deployment:
- Use a real public domain and ensure the pages intended for search engines are publicly accessible.
- Add a `sitemap.xml` and verify the domain in Google Search Console.
- Submit the sitemap and wait for Google to crawl and index it.

**Privacy note:** Contact records and account pages require login and are not public/indexable. A public landing page can be indexed, but private contacts must remain private.

## Project structure

- `contact_manager/` — Django project configuration
- `contacts/` — contact model, forms, views and URLs
- `templates/` — Django HTML templates
- `static/css/style.css` — responsive styling
- `db.sqlite3` — created automatically after migrations
