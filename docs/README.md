# Appointment Project Documentation

## Build and Run Instructions

### Prerequisites
- Python 3.8 or higher
- Virtual environment (venv)

### Setup Steps

1. **Create Virtual Environment**
   ```
   python -m venv venv
   ```

2. **Activate Environment**
   ```
   venv\Scripts\activate  # On Windows
   ```

3. **Install Dependencies**
   ```
   pip install -r requirements.txt
   ```
   Note: If Pillow fails to install, use:
   ```
   pip install pillow --no-build-isolation
   ```

4. **Database Migration**
   ```
   python manage.py migrate
   ```

5. **Create Superuser**
   ```
   python manage.py createsuperuser
   ```
   Follow prompts to create admin user.

6. **Load Sample Data** (optional)
   ```
   python manage.py loaddata fixtures/initial_data.json
   ```

7. **Run Development Server**
   ```
   python manage.py runserver
   ```

8. **Access Application**
   Open browser to: http://127.0.0.1:8000/

### Demo Users
- **Superuser**: username `superadmin`, password `admin123`
- **Doctor**: username `doctor1`, password `Abcdefgh.1`
- **Patient**: username `patient1`, password `Abcdefgh.1`

## Code Documentation

This project uses Sphinx to generate code documentation from Python docstrings.

### Building Documentation

1. **Install Sphinx** (if not already installed)
   ```
   pip install sphinx
   ```

2. **Build HTML Documentation**
   ```
   cd docs
   make html  # On Unix/Linux
   make.bat html  # On Windows
   ```

3. **View Documentation**
   Open `docs/_build/html/index.html` in your browser.

### Documentation Structure

The documentation includes:
- All Django models with their fields and methods
- Views and their docstrings
- Admin configurations
- Utilities and mixins
- Test modules

### Regenerating API Docs

If you add new code or update docstrings, regenerate the RST files:
```
cd docs
sphinx-apidoc -o . .. --force --module-first --separate
```

Then rebuild:
```
make html
```

## Project Structure

- `accounts/` - User management and authentication
- `bookings/` - Appointment booking system
- `core/` - Core models and shared functionality
- `doctors/` - Doctor profiles and management
- `patients/` - Patient profiles and management
- `templates/` - HTML templates
- `static/` - Static assets (CSS, JS, images)
- `fixtures/` - Sample data for testing
- `tests/` - Unit and integration tests