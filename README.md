# JobTrack - Job Application Tracker

## Overview

JobTrack is a Django-based web application that helps job seekers record their job applications, schedule interviews and follow their progress from one dashboard.

## 🌐 Live Demo

https://jobtrack-mbdd.onrender.com/

The demo runs on a free plan, so the first load can take about a minute.

## Features

- Register, log in, change password and edit profile with a profile picture
- Reset password with an email OTP (5-minute expiry, 5-attempt limit)
- Add, view, edit and delete job applications
- Search by company, job title or location, and filter by status
- Pagination, with 10 applications per page
- Schedule interviews and view them as today, upcoming, overdue, completed or cancelled
- Automatic application status updates when interviews change
- Dashboard with Chart.js graphs, offer rate and recent applications
- Each user can access only their own applications and interviews

## Screenshots

The records shown are sample data.

### Dashboard

![Dashboard summary](screenshots/dashboard-summary.png)

![Dashboard charts](screenshots/dashboard-charts.png)

### Job Applications

![Job applications list](screenshots/applications.png)

### Interviews

![Interviews page](screenshots/interviews.png)

### Login

![Login page](screenshots/login.png)

## Technologies Used

- Python
- Django
- PostgreSQL
- HTML
- CSS
- Bootstrap 5
- JavaScript
- Chart.js

## Installation

You need Python 3.11 or later, Git and PostgreSQL.

**1. Clone the project**

```bash
git clone https://github.com/bhuvanshashank04/JobTrack.git
cd JobTrack
```

**2. Create and activate a virtual environment**

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

macOS/Linux:

```bash
source .venv/bin/activate
```

**3. Install the requirements**

```bash
pip install -r requirements.txt
```

**4. Set up the database and environment variables**

Create an empty PostgreSQL database. Then copy `.env.example` to a new file named `.env` and fill in your own values.

`EMAIL_HOST_USER` and `EMAIL_HOST_PASSWORD` are needed only for password reset emails. For Gmail, use an app password.

**5. Create the tables and start the server**

```bash
python manage.py migrate
python manage.py runserver
```

Visit:

http://127.0.0.1:8000

## Author

Bhuvan Shashank Gantakolla

- GitHub: [bhuvanshashank04](https://github.com/bhuvanshashank04)
- LinkedIn: [Bhuvan Shashank Gantakolla](https://www.linkedin.com/in/bhuvan-shashank-gantakolla-b31523221)
