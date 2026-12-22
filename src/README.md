# Mergington High School Activities API

A super simple FastAPI application that lets students view extracurricular activities and teachers manage student registrations.

## Features

- View all available extracurricular activities
- Teacher sign-in to register and unregister students
- Public view of activities and their participants

## Getting Started

1. Install the dependencies:

   ```
   python -m pip install -r requirements.txt
   ```

2. Run the application:

   ```
   uvicorn src.app:app --reload
   ```

   Configure teacher access in the server environment before starting the app:

   - `TEACHER_USERNAME` and `TEACHER_PASSWORD` set the teacher login.
   - `SESSION_SECRET_KEY` should be a long, random value, especially when using
     multiple workers or restarting the app while teachers are signed in.
   - Set `SESSION_COOKIE_SECURE=true` when serving the app over HTTPS.

   Do not commit teacher credentials or session secrets to the repository.
   Without teacher credentials configured, activities remain viewable but
   registration changes are disabled.

3. Open your browser and go to:
   - API documentation: http://localhost:8000/docs
   - Alternative documentation: http://localhost:8000/redoc

## API Endpoints

| Method | Endpoint                                                              | Description                                                |
| ------ | --------------------------------------------------------------------- | ---------------------------------------------------------- |
| GET    | `/activities`                                                         | Get all activities and participants (public)              |
| GET    | `/auth/status`                                                        | Check the current browser's teacher sign-in status         |
| POST   | `/auth/login`                                                         | Sign in with the configured teacher username and password |
| POST   | `/auth/logout`                                                        | Sign out the current browser                               |
| POST   | `/activities/{activity_name}/signup?email=student@mergington.edu`     | Register a student (teacher sign-in required)              |
| DELETE | `/activities/{activity_name}/unregister?email=student@mergington.edu` | Unregister a student (teacher sign-in required)            |

## Data Model

The application uses a simple data model with meaningful identifiers:

1. **Activities** - Uses activity name as identifier:

   - Description
   - Schedule
   - Maximum number of participants allowed
   - List of student emails who are signed up

2. **Students** - Uses email as identifier:
   - Name
   - Grade level

All data is stored in memory, which means data will be reset when the server restarts.
