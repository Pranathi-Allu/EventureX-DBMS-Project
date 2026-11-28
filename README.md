# EventureX – Club Management Portal
EventureX is a web-based club and community management portal for IIIT Kottayam. It provides features for student registration, login, browsing clubs and events, creating posts, viewing notifications, managing profiles, and reviewing club applications.

## Tech Stack
- Frontend: React, Vite, React Router, Bootstrap, CSS
- Backend: Python, Flask, Flask-CORS
- Database: MySQL
- Integrations: Gmail SMTP for OTP emails and Google Sheets API for club applications

## Project Structure
```
DBMS_Project/
├── Backend/
│   ├── app.py              # Flask API
│   └── database.py         # MySQL database and table setup
├── public/
├── src/
│   ├── Components/         # React pages and components
│   ├── Store/
│   ├── App.jsx             # Application routes
│   └── main.jsx            # React entry point
├── package.json
└── vite.config.js
```

## Prerequisites
Install the following:
- Node.js and npm
- Python 3
- MySQL Server

## Setup and Installation
### 1. Clone the repository
```
git clone <repository-url>
cd DBMS_Project
```

### 2. Set up the MySQL database
Make sure MySQL Server is running.

Update the MySQL connection details in Backend/database.py, then run:
```
python Backend/database.py
```

This creates the club_management database and the required users and allowed_roll_numbers tables.

### 3. Set up the backend
Create and activate a Python virtual environment.

Windows:
```
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

macOS/Linux:
```
python3 -m venv .venv
source .venv/bin/activate
```

Install the backend dependencies:
```
pip install Flask Flask-Cors mysql-connector-python gspread google-auth
```

Configure the Gmail SMTP credentials in Backend/app.py for OTP email functionality.

For the club applications feature, configure the Google service-account credentials and share the required Google Sheet with the service account.

### 4. Set up the frontend
From the project root, run:
```
npm install
```

## Running the Project
Run the backend and frontend in two separate terminals.

Terminal 1 – Backend:
```
python Backend/app.py
```

The Flask server runs at:
```
http://127.0.0.1:5000
```

Terminal 2 – Frontend:
```
npm run dev
```
Open the URL displayed by Vite, usually:
```
http://localhost:5173
```

Make sure MySQL is running before starting the backend.

## Application Workflow
1. Registration: Students enter their college ID and email address and request an OTP.
2. OTP Verification: The backend sends an OTP through Gmail. The college ID is checked against the allowed roll-number list.
3. Login: Registered students log in using their college ID and password.
4. Home Page: Users can navigate through the available clubs and community sections.
5. Clubs and Events: Users can view club information and events. The event interface also supports event creation.
6. Posts and Notifications: Users can create posts and view available posts and notifications.
7. Profiles: Students can view and update profile information.
8. Club Applications: Application responses are retrieved from the configured Google Sheet.

## API Endpoints
| Method | Endpoint | Description |
|---|---|---|
| POST | `/send-otp` | Sends an OTP to the student's email |
| POST | `/register` | Registers a student after validation |
| POST | `/login` | Authenticates a student |
| GET | `/events` | Retrieves events |
| POST | `/events` | Creates an event |
| GET | `/posts` | Retrieves posts |
| POST | `/posts` | Creates a post |
| DELETE | `/posts/<post_index>` | Deletes a post |
| GET | `/applications` | Retrieves club applications from Google Sheets |
| POST | `/search` | Searches supported clubs and events |

## Build and Lint
To create a production frontend build:
```
npm run build
```
To check the frontend code with ESLint:
```
npm run lint
```

Notes
- Events and posts are currently stored in backend memory, so they are cleared when the Flask server restarts.
- Some profile and application-related UI data is stored in browser localStorage.
- Configure your own MySQL, Gmail, and Google Sheets credentials before running the project.
- Do not commit passwords, API credentials, or Google service-account JSON keys to GitHub.
