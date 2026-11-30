# INVIGILIX – Centralized Faculty Allocation System

### A Web-Based Examination Hall and Invigilator Allocation Management System

## 📌 Project Overview

INVIGILIX is a web-based application developed to simplify and digitize the examination hall and faculty invigilation allocation process.

Traditionally, faculty members receive examination duty allocation details through PDF documents, making it difficult to individually check duty schedules, examination details, and assigned halls.

INVIGILIX addresses this problem by providing a centralized platform where administrators can manage examination activities and faculty members can securely log in to view their individual examination duties, timetables, and notifications.

## 🎯 Objectives

- Digitize the examination duty allocation process.
- Provide individual login access for faculty members.
- Simplify examination hall and faculty management.
- Avoid duplicate faculty and hall allocations.
- Identify timetable and examination duty conflicts.
- Improve communication through notifications.
- Generate organized examination duty reports.

## ✨ Key Features

### 1. Admin Dashboard
- Centralized administrative dashboard.
- Overview of faculty, examinations, halls, timetables, and allocated duties.
- Manage examination-related information.

### 2. Faculty Management
- Add and manage faculty details.
- Maintain department, email, phone number, and login credentials.
- Individual faculty accounts.

### 3. Timetable Management
- Add faculty teaching schedules.
- Manage subjects, semesters, days, and timings.
- Detect overlapping timetable entries.

### 4. Examination Management
- Add examination details.
- Maintain examination name, subject, department, semester, date, and timings.
- Record student count.

### 5. Hall Management
- Add and manage examination halls.
- Maintain building names and seating capacities.
- Validate hall capacity during allocation.

### 6. Duty Allocation
- Assign faculty members to examination halls.
- Validate faculty availability against existing duties and timetables.
- Prevent overlapping faculty duties.
- Prevent duplicate hall bookings.
- Automatically generate faculty notifications after allocation.

### 7. Faculty Dashboard
Faculty members can log in using their individual credentials to:
- View personal examination duty details.
- Check examination dates and timings.
- View assigned hall and building information.
- Access their teaching timetable.
- Receive examination duty notifications.
- Track upcoming examination duties.

### 8. Conflict Management
- Identify faculty double-booking.
- Detect hall double-booking.
- Identify timetable clashes.
- Display conflict severity.

### 9. Reports and Export
- View examination duty reports.
- Filter reports by examination, faculty, and date.
- Export duty allocation reports in CSV format.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Webpage structure |
| CSS3 | Styling and layout |
| JavaScript | Frontend interactions |
| Python | Backend programming |
| Flask | Web application framework |
| SQLite | Database management |
| Werkzeug | Password hashing and authentication |
| Git & GitHub | Version control and project hosting |

## 🏗️ System Architecture

The application follows a simple three-layer architecture:

1. **Frontend Layer:** HTML, CSS, and JavaScript for user interaction.
2. **Backend Layer:** Python Flask handles authentication, application logic, allocation, and conflict detection.
3. **Database Layer:** SQLite stores faculty details, examinations, halls, timetables, duty allocations, and notifications.

## 🗄️ Database Structure

The application uses the following main database tables:

- Faculty
- Timetable
- Examinations
- Halls
- Duty Allocations
- Notifications

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

**Step 1: Clone the repository**

```bash
git clone https://github.com/bhavitha7604/INVIGILIX---Centralized-Faculty-Allocation-System.git
```

**Step 2: Open the project folder**

```bash
cd INVIGILIX---Centralized-Faculty-Allocation-System
```

**Step 3: Install dependencies**

```bash
pip install flask werkzeug
```

**Step 4: Run the application**

```bash
python app.py
```

**Step 5: Open in your browser**

```text
http://127.0.0.1:5000/
```

## 🔐 User Roles

**Administrator**
- Manages faculty information.
- Maintains examination details.
- Manages halls and timetables.
- Allocates invigilation duties.
- Monitors conflicts and generates reports.

**Faculty**
- Logs in using individual credentials.
- Views assigned examination duties.
- Checks personal timetable.
- Receives notifications.

## 🌱 Project Impact

INVIGILIX aims to make examination management more organized, accessible, and efficient by reducing manual work and simplifying communication between administrators and faculty members.

It supports:

- **SDG 4 – Quality Education:** Supports efficient academic examination administration.
- **SDG 9 – Industry, Innovation and Infrastructure:** Promotes digital solutions for institutional management.
- **SDG 12 – Responsible Consumption and Production:** Reduces dependence on repeated paper-based duty documents.

## 🚀 Future Enhancements

- Automated faculty duty allocation.
- Email and SMS notifications.
- Advanced faculty availability management.
- PDF report generation.
- Improved analytics and allocation insights.
- Cloud-based database integration.

## 👩‍💻 Developed By

**Project Name:** INVIGILIX – Centralized Faculty Allocation System

**Domain:** Software Development – Web-Based Application and Database Management

**Institution:** Ballari Institute of Technology and Management (BITM)

**Department:** Electronics and Communication Engineering (ECE)

---

*INVIGILIX – Simplifying Examination Management Through Technology.*
