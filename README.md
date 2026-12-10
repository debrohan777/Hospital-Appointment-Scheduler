#Hospital Appointment Scheduler (CS 393 Python Lab)

A menu-driven Python console application for managing hospital doctors and scheduling patient appointments with real-time double-booking conflict detection.

## Team Members
- **[Member 1 Name]** — Roll No: [Roll No. 1]
- **[Member 2 Name]** — Roll No: [Roll No. 2]
- **[Member 3 Name]** — Roll No: [Roll No. 3]

**Institution:** Dr. B. C. Roy Engineering College, Durgapur  
**Department:** Computer Science & Engineering (3rd Semester)  
**Subject:** Python Lab (CS 393)

## Features
- Add new doctors with unique Doctor ID, name, and specialization
- View all doctors or filter doctors by specialization
- Check real-time available and booked clinic time slots per doctor and date
- Book patient appointments with input validation (age, 10-digit phone, date/time format)
- Automatic time-slot conflict detection to prevent double-booking
- Modify existing appointments (doctor, date, or time) with conflict re-verification
- Cancel confirmed appointments with confirmation prompt
- Search appointments by patient name or doctor name
- Display chronologically sorted date-wise appointment schedules
- Pre-loaded sample doctors (`D101`–`D105`) and appointments (`A1001`–`A1003`) for quick testing

## Tech Stack
- **Language:** Python 3.x
- **Standard Library:** `datetime` (for date and 24-hour time validation)
- **Data Structures:** Dictionaries (`doctors`) and Lists of Dictionaries (`appointments`)

## How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/hospital-appointment-scheduler-python.git
   cd hospital-appointment-scheduler-python
