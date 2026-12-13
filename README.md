# MediQueue – Clinic Appointment and Queue Management Platform

MediQueue is a full-stack platform designed to help small clinics manage appointments and walk-in patients more efficiently. Patients can book appointment slots online, while clinic staff can manage appointments and the live queue through a centralized interface.

## Problem

Small clinics often manage appointments and walk-in patients using paper registers or manual processes. This can lead to crowded waiting rooms, long waiting times, scheduling conflicts, and limited visibility into queue status.

MediQueue aims to organize appointment booking and queue management in one platform.

## Features

- Online appointment slot booking for patients.
- Management of appointments and walk-in patients.
- Live queue status for patients and clinic staff.
- Separate access roles for patients, doctors, and receptionists.
- Token-based authentication.
- Doctor dashboard for viewing the day's appointments.
- PostgreSQL database for patients, doctors, slots, and appointments.
- Transactional checks to help prevent double-booking.
- Cloud deployment using Azure, as described in the project profile.

## Technology Stack

- **Frontend:** React.js, Redux
- **Backend:** FastAPI, RESTful APIs
- **Database:** PostgreSQL
- **Cloud:** Microsoft Azure
- **Version control:** Git and GitHub

## How It Works

1. A patient accesses the application and views available appointment slots.
2. The patient books an available slot.
3. The backend validates slot availability and uses transactional checks to prevent conflicting bookings.
4. Appointment information is stored in PostgreSQL.
5. Receptionists manage walk-in patients and the clinic queue.
6. Doctors use their dashboard to view the day's appointments.
7. Patients and staff can view queue status through the application.

## Architecture Overview

```text
Patient / Doctor / Receptionist
              |
              v
       React.js + Redux
              |
              v
        FastAPI REST API
              |
       +------+------+
       |             |
       v             v
 Authentication   Appointment
 & Role Access    and Queue Logic
       |             |
       +------+------+
              |
              v
          PostgreSQL
              |
              v
       Clinic Dashboards

       Azure Deployment
```

## Database Design

The project profile identifies these core database entities:

| Entity | Purpose |
|---|---|
| Patients | Stores patient records |
| Doctors | Stores doctor records |
| Slots | Represents appointment slots |
| Appointments | Stores booked appointments |

Indexes are used for slot and date lookups. Transactional checks are used to prevent double-booking.

## Repository Structure

The following is a suggested structure. Adapt it to the actual codebase.

```text
MediQueue/
├── backend/
│   ├── main.py
│   ├── routes/
│   ├── services/
│   ├── models/
│   ├── database/
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── store/
│   │   └── services/
│   └── package.json
├── docs/
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.10 or later
- Node.js and npm
- PostgreSQL

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/MediQueue-Clinic-Queue-Management.git
cd MediQueue-Clinic-Queue-Management
```

### 2. Backend setup

```bash
cd backend
python -m venv venv
```

Activate the environment:

**Windows**
```bash
venv\Scripts\activate
```

**macOS/Linux**
```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the database connection and other required settings using the environment-variable names defined by the application.

Start the API using the actual FastAPI entry point. A common command is:

```bash
uvicorn main:app --reload
```

### 3. Frontend setup

In a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

> **Implementation note:** Confirm the actual entry point, package scripts, environment variables, database migrations, and Azure deployment configuration in the source code before publishing these instructions as final.

## Security Notes

- Keep secrets and database credentials out of source control.
- Store authentication tokens securely.
- Enforce role permissions on the backend, not only in the frontend.
- Validate appointment availability on the server before confirming a booking.

## Future Improvements

- Automated appointment reminders.
- Estimated waiting-time calculation.
- Clinic-level analytics and reports.
- Multi-clinic support.
- Improved queue notifications.
- Accessibility and mobile usability improvements.


