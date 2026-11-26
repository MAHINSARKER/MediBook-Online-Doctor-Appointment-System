# MediBook-Online-Doctor-Appointment-System

MediBook is a web-based platform that makes it easy for patients to find doctors and book, cancel, or reschedule appointments online. Doctors can manage their schedules and patient records, and administrators can manage doctors and view reports.

This repository contains the **Software Quality Assurance and Test Plans** for MediBook
## Features

- Patient registration and login with OTP verification, CAPTCHA, and account lockout
- Doctor search by specialization, with filters for location, fee, and rating
- Appointment booking with double-booking prevention, plus cancellation and rescheduling
- Email and SMS notifications for confirmations and reminders
- Prescriptions and medical records: upload, view, and download
- Doctor and admin dashboards for schedules, appointments, and reports

## Tech Stack

- React.js
- Node.js
- Express
- PostgreSQL
- bKash/Nagad Payment API

## Testing Summary

| Item | Details |
|---|---|
| Test Plan ID | SQT-C04 |
| Test Cases | 15 (11 passed, 4 failed) |
| Tools | Manual testing, Selenium WebDriver, Apache JMeter, Git/GitHub |

### Known Failures

- **TC-1:** OTP delivery
- **TC-4:** Search by specialization
- **TC-8:** Double-booking prevention
- **TC-15:** Admin report generation

## License

This project was created for academic purposes.
