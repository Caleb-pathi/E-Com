# E-Com

A Django-based e-commerce web application.

## Features

- User authentication
- Product listing and management
- Conversations (messaging)
- Admin interface

## Getting Started

### Prerequisites

- Python 3.8+
- pip

### Installation

1. **Clone the repository:**
   ```sh
   git clone https://github.com/Caleb-pathi/E-Com.git
   cd E-Com
   ```

2. **Install dependencies:**
   ```sh
   pip install -r requirements.txt
   ```
   If `requirements.txt` does not exist, install manually:
   ```sh
   pip install django pillow
   ```

3. **Apply migrations:**
   ```sh
   python manage.py migrate
   ```

4. **Create a superuser (optional, for admin access):**
   ```sh
   python manage.py createsuperuser
   ```

5. **Run the development server:**
   ```sh
   python manage.py runserver
   ```

6. **Visit the app:**
   Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in your browser.

## Project Structure

- `puddle/` - Main Django project folder
- `media/` - Uploaded media files (ignored in git)
- `db.sqlite3` - SQLite database (ignored in git)

## Notes

- Do not commit sensitive information or your database file.
- Add any additional dependencies you use to `requirements.txt`.
