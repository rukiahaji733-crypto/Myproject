# Clinic Appointment System - AI Agent Instructions

## Project Overview
Django-based web application for managing clinic appointments. Users (patients) can book appointments with doctors, view their appointments, and cancel them. Admins can manage via Django admin.

## Architecture
- **Core Models** (`Clinicapp/models.py`):
  - `Patient`: first_name, last_name, phone, email
  - `Doctor`: name, specialization
  - `Appointment`: patient (FK), doctor (FK), date, time
- **Views** (`Clinicapp/views.py`):
  - `login`: Authenticate users
  - `home`: Landing page
  - `book_appointment`: Create patient if needed, book appointment
  - `appointment_list`: Display appointments with patient/doctor details
  - `cancel_appointment`: Delete appointment (no status field)
  - `logout_view`: Log out user
- **Templates** (`Clinicapp/Templates/`): Bootstrap-styled HTML forms and lists
- **URLs** (`Clinicapp/urls.py`): Route mappings
- **Settings** (`myClinicproject/settings.py`): Django config with Clinicapp app

## Development Workflow
1. Activate virtual environment: `.\MyEnvironment\Scripts\Activate.ps1`
2. Apply migrations: `python myClinicproject\manage.py makemigrations && python myClinicproject\manage.py migrate`
3. Run development server: `python myClinicproject\manage.py runserver`
4. Create admin user: `python myClinicproject\manage.py createsuperuser`
5. Access at http://127.0.0.1:8000/ (login required)

## Coding Patterns
- **Patient Creation**: Split full name input into `first_name`/`last_name` (e.g., "John Doe" → first_name="John", last_name="Doe")
- **Safe Lookups**: Use `get_object_or_404` for model retrieval to avoid 500 errors
- **Appointment Queries**: Use `select_related('patient', 'doctor')` in list views for N+1 query prevention
- **Cancellation Logic**: Check `hasattr(appointment, 'status')` before setting; otherwise delete (current model lacks status)
- **Authentication**: Leverage Django's built-in auth; redirect to 'home' on login success
- **Comments**: Use Swahili for contextual notes (e.g., "chukua list ya doctors")
- **Form Handling**: Use `request.POST.get()` for safe field access; include `{% csrf_token %}` in templates
- **Styling**: Bootstrap 5.3.8 via CDN for responsive UI

## Dependencies
- Django 6.0.1
- SQLite (default DB)
- Bootstrap 5.3.8 (CDN)

## Key Files
- `Clinicapp/models.py`: Data models
- `Clinicapp/views.py`: Request handling
- `myClinicproject/settings.py`: Project config
- `Clinicapp/Templates/login.html`: Auth form
- `Clinicapp/Templates/add_appointment.html`: Booking form