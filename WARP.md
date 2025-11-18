# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a Django tutorial project implementing a polls application. The project follows Django's official tutorial structure and demonstrates basic Django concepts including models, views, URLs, and the admin interface.

**Django Version:** 5.2  
**Python Version:** 3.13.1  
**Database:** SQLite3  

## Architecture

### Project Structure
- `mysite/` - Main Django project directory containing settings and root URL configuration
- `polls/` - Django app implementing a polling system with Questions and Choices
- Virtual environment is set up in the project root with dependencies installed in `lib/`

### Key Components
- **Models**: `Question` and `Choice` models with foreign key relationship
- **Views**: Basic HTTP response views (currently minimal implementation)
- **URLs**: Root URLs route `/polls/` to the polls app, polls app handles index view
- **Database**: SQLite database with applied migrations for polls models
- **Admin**: Django admin interface available (though models not yet registered)

### Data Model
```
Question:
- question_text (CharField, max_length=200)
- pub_date (DateTimeField)

Choice:
- choice_text (CharField, max_length=200)
- votes (IntegerField, default=0)
- question (ForeignKey to Question)
```

## Development Commands

### Environment Setup
```bash
# Activate virtual environment (project has venv in root directory)
source bin/activate

# Install dependencies (if needed)
pip install django
```

### Server Management
```bash
# Start development server
python manage.py runserver

# Start server on specific port
python manage.py runserver 8080

# Start server accessible from other machines
python manage.py runserver 0.0.0.0:8000
```

### Database Operations
```bash
# Create new migrations after model changes
python manage.py makemigrations

# Apply migrations
python manage.py migrate

# Show migration status
python manage.py showmigrations

# View SQL for specific migration
python manage.py sqlmigrate polls 0001

# Open database shell
python manage.py dbshell
```

### Django Shell & Admin
```bash
# Open Django interactive shell
python manage.py shell

# Create superuser for admin access
python manage.py createsuperuser

# Check for common issues
python manage.py check
```

### Testing
```bash
# Run all tests
python manage.py test

# Run tests for specific app
python manage.py test polls

# Run specific test
python manage.py test polls.tests.TestClassName
```

### App Management
```bash
# Create new Django app
python manage.py startapp appname

# Collect static files (when needed)
python manage.py collectstatic
```

## Development Workflow

### Adding New Models
1. Define model in `polls/models.py`
2. Run `python manage.py makemigrations polls`
3. Run `python manage.py migrate`
4. Register model in `polls/admin.py` if admin access needed

### Adding New Views
1. Create view function in `polls/views.py`
2. Add URL pattern in `polls/urls.py`
3. Update `mysite/urls.py` if needed for new app URLs

### Key Settings
- **DEBUG**: Currently set to `True` for development
- **TIME_ZONE**: Set to `America/Mexico_City`
- **SECRET_KEY**: Development key present (change for production)
- **ALLOWED_HOSTS**: Currently empty (development only)

## Project State

The project appears to be in early tutorial stages:
- Basic models are defined and migrated
- Simple "Hello, world" view is implemented
- Admin site is available but models not yet registered
- Templates directory not yet created
- Static files not yet configured

## URLs

- `/admin/` - Django admin interface
- `/polls/` - Polls app index (returns "Hello, world" message)
