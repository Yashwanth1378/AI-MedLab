# AI-MedLab – AI-Powered Medical Laboratory System

## Description

AI-MedLab is an AI-driven medical laboratory management system designed to streamline lab operations. It offers role-based dashboards for patients, doctors, and lab technicians, facilitating efficient management of medical tests, reports, and analytics. Built using the MERN stack (MongoDB, Express.js, React, Node.js) and Python (scikit-learn, TensorFlow) for AI/ML-based medical data analysis, it provides a secure, interactive, and intelligent platform for healthcare automation.

## Features

- **Role-Based Dashboards**: Separate interfaces for patients, doctors, and lab technicians
- **AI/ML Integration**: Automated prediction and report generation from medical data
- **Secure Data Storage**: Patient data stored in MongoDB with robust backend APIs
- **Interactive Frontend**: Built with React.js, providing a responsive and user-friendly UI

## Technologies Used

- **Frontend**: React.js, Redux, HTML5, CSS3, JavaScript
- **Backend**: Node.js, Express.js
- **Database**: MongoDB
- **AI/ML**: Python, scikit-learn, TensorFlow
- **Tools**: Git/GitHub, VS Code, Postman, npm

## Project Structure

```
AI-MedLab/
│
├── backend/      # Node.js/Express server, API routes, MongoDB connection
├── frontend/     # React.js frontend with Redux
├── AI-Models/    # Python scripts for AI/ML analysis
├── readme.md     # Project documentation
├── .gitignore    # Git ignore file
```

## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/Yashwanth1378/AI-MedLab.git
cd AI-MedLab
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file:

```text
MONGO_URI=<Your MongoDB URI>
PORT=5000
```

Run the backend server:

```bash
npm start
```

### 3. Frontend Setup

```bash
cd ../frontend
npm install
npm start
```

Opens in browser at `http://localhost:<port>` (for example).

### 4. Python Dependencies (for AI/ML modules)

```bash
pip install -r requirements.txt
```

Make sure Python 3.x is installed.

## API Endpoints

### Authentication

| Method | Endpoint             | Description           |
|--------|----------------------|----------------------|
| POST   | /api/auth/register   | Register a new user  |
| POST   | /api/auth/login      | Login a user         |

### Patients

| Method | Endpoint             | Description           |
|--------|----------------------|----------------------|
| GET    | /api/patients        | List all patients    |
| POST   | /api/patients        | Add a new patient    |
| GET    | /api/patients/:id    | Get patient details  |

### Doctors

| Method | Endpoint             | Description           |
|--------|----------------------|----------------------|
| GET    | /api/doctors         | List all doctors     |
| POST   | /api/doctors         | Add a new doctor     |
| GET    | /api/doctors/:id     | Get doctor details   |

### Lab Technicians

| Method | Endpoint             | Description                 |
|--------|----------------------|-----------------------------|
| GET    | /api/labtechs        | List all lab technicians    |
| POST   | /api/labtechs        | Add a new lab technician    |
| GET    | /api/labtechs/:id    | Get lab technician details  |

## How to Use

- Run backend and frontend as described above
- Register as a patient, doctor, or lab technician
- Explore dashboards and submit sample test data
- AI module will generate predictions and reports automatically

## Notes

- Ensure MongoDB is running (local or Atlas)
- Activate Python environment to run AI/ML scripts
- Backend and frontend servers must run simultaneously