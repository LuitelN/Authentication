# Flask Authentication App

This is a simple web application built with Flask that implements user registration, login, and session-based authentication using `Flask-Login`, `Flask-WTF`, and `Flask-Bcrypt`. The application uses `SQLite` for data storage and `SQLAlchemy` as the ORM.

I'm still working on this to make it a fully completed authentication system and yet to add coupon creation and redemption related features. 

## Features

- User Registration with validation
- Secure Password Hashing with Bcrypt
- User Login with session management
- Protected Dashboard Route (accessible only to logged-in users)
- User Logout
- SQLite Database Integration
- Form handling with Flask-WTF

## Technologies Used

- Python 3
- Flask
- Flask-SQLAlchemy
- Flask-Login
- Flask-WTF
- Flask-Bcrypt
- SQLite

## Getting Started

### Prerequisites

Ensure you have Python and `pip` installed. Then install the required dependencies. 

```bash
pip install Flask Flask-SQLAlchemy Flask-Login Flask-WTF Flask-Bcrypt
