
# RandevuPro

**Web-Based Appointment & Business Management System**

[Türkçe](README_TR.md) | **English**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Resend](https://img.shields.io/badge/Resend-000000?style=flat-square&logo=resend&logoColor=white)
![Showcase](https://img.shields.io/badge/Repository-Showcase-7C3AED?style=flat-square)

## Overview

RandevuPro is a web-based appointment management application I developed for service-based businesses.

The application brings customer bookings, employee schedules, service management, and daily business operations together in a single platform. It provides dedicated interfaces for customers, business owners, employees, and system administrators.

The project focuses on backend development, relational database design, role-based authorization, and practical business workflows.

![RandevuPro Customer Interface](customer-home.png)

## Application Features

### Customer Interface

- Browse available services and employees
- Select appointment dates and available time slots
- Complete bookings with email verification
- Look up existing appointments
- Access applicable promotional campaigns

### Business Owner Panel

- Manage appointments, employees, and services
- Configure employee permissions and working hours
- Manage leave and time-off schedules
- Create and manage promotional campaigns
- Review appointment activity history
- Customize the customer-facing business page

### Employee Panel

- View assigned appointments
- Manage appointments according to assigned permissions
- Access personal working schedules
- Submit and track time-off requests

### Super Admin Panel

A separate administration interface for system-level management.

## Technical Stack

| Category | Technologies |
| --- | --- |
| Backend | Python, Flask |
| Database | PostgreSQL |
| Frontend | HTML5, CSS3, JavaScript |
| Email Integration | Resend |
| Authentication | Session-based authentication |
| Authorization | Role-based access control |
| Security | CSRF protection, login rate limiting |
| Version Control | Git, GitHub |

## Application Structure

The application separates customer-facing functionality from internal business management operations.

Each user role has a dedicated interface and access permissions based on its responsibilities.

| User Role | Responsibilities |
| --- | --- |
| Customer | Service selection, appointment booking, appointment lookup |
| Business Owner | Business operations, staff, services, appointments, permissions |
| Employee | Assigned appointments, working schedules, time-off requests |
| Super Admin | System-level administration |

Flask handles application logic and request processing, while PostgreSQL stores application data. Resend is used for email-related workflows.

## Screenshots

### Customer Interface

#### Home Page

The public business page introduces available services and provides access to the appointment booking process.

![Customer Home Page](customer-home.png)

#### Services

Customers can browse available services before making an appointment.

![Customer Services](customer-services.png)

#### Appointment Booking

The booking interface allows customers to select a service, employee, date, and available time slot.

![Appointment Booking](customer-booking.png)

#### Appointment Lookup

Customers can access information about their existing appointments.

![Appointment Lookup](customer-lookup.png)

### Business Owner Panel

#### Dashboard

A centralized interface for monitoring appointments and managing daily business operations.

![Business Owner Dashboard](owner-dashboard.png)

#### Employee Management

Business owners can manage employees, working schedules, and staff permissions.

![Employee Management](owner-employees.png)

#### Service Management

The service management interface allows business owners to organize and update available services.

![Service Management](owner-services.png)

### Employee Panel

#### Dashboard

Employees can access their assigned appointments and relevant operational information.

![Employee Dashboard](employee-dashboard.png)

#### Appointment Management

Employees can review and manage appointments according to their assigned permissions.

![Employee Appointments](employee-appointments.png)

#### Time-Off Requests

Employees can submit time-off requests and track their status.

![Employee Time-Off Requests](employee-time-off-requests.png)

## Security

The application incorporates security mechanisms to protect user sessions, restrict unauthorized access, and control sensitive operations.

- Session-based authentication
- Role-based access control
- CSRF protection for sensitive operations
- Login rate limiting
- Permission-based employee operations
- Protected management API endpoints

## Development Focus

This project allowed me to work on several aspects of web application development:

- Backend development with Python and Flask
- Relational database design and PostgreSQL integration
- Authentication and authorization workflows
- Multi-role application architecture
- Appointment scheduling and business logic
- Email service integration
- Administrative dashboard development
- Application security and access control

## Project Status

**Portfolio Version 1.0**

RandevuPro is a personal software engineering project developed to demonstrate a multi-role appointment and business management application.

This repository presents the application interfaces, implemented features, technical stack, and selected development details.

## Source Code & Availability

The complete application source code is maintained in a private repository.

This public repository serves as a project showcase and contains documentation and interface screenshots.

The application source code is not publicly distributed through this repository.

## Developer

**Sude Güngör**

Software Developer | Backend, Web & Mobile Development

[![Portfolio](https://img.shields.io/badge/Portfolio-7C3AED?style=for-the-badge&logo=netlify&logoColor=white)](https://sudegungor.netlify.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sudengungor/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sudenurgungor)

---

Designed and developed by Sude Güngör.
