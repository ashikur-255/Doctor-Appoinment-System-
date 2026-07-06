<div align="center">

# 🏥 Doctor Appointment Management System

### Modern Healthcare Management Platform Built with ASP.NET Core MVC

A secure, scalable, and responsive doctor appointment management system featuring online appointment booking, role-based authentication, online payment integration, and an intuitive dashboard for patients, doctors, and administrators.

<p>

![.NET](https://img.shields.io/badge/.NET-ASP.NET%20Core%20MVC-512BD4?style=for-the-badge&logo=dotnet)
![C#](https://img.shields.io/badge/C%23-Latest-239120?style=for-the-badge&logo=c-sharp)
![SQL Server](https://img.shields.io/badge/SQL%20Server-Database-CC2927?style=for-the-badge&logo=microsoftsqlserver)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap)
![Identity](https://img.shields.io/badge/Auth-ASP.NET%20Identity-0A66C2?style=for-the-badge)

</p>

![License](https://img.shields.io/github/license/yourusername/DoctorAppointmentSystem)
![Stars](https://img.shields.io/github/stars/yourusername/DoctorAppointmentSystem)
![Forks](https://img.shields.io/github/forks/yourusername/DoctorAppointmentSystem)
![Issues](https://img.shields.io/github/issues/yourusername/DoctorAppointmentSystem)

</div>

---

# 📖 Overview

The **Doctor Appointment Management System** is a complete healthcare solution developed using **ASP.NET Core MVC**, **Entity Framework Core**, and **SQL Server**.

It simplifies appointment scheduling by allowing patients to book appointments online while enabling doctors and administrators to efficiently manage schedules, patients, appointments, and payments from dedicated dashboards.

The project follows the **MVC Architecture**, ensuring clean code organization, maintainability, scalability, and high performance.

---

# 📸 Screenshots

## Doctor-Appoinment Home Page

![Home]<img width="2850" height="1542" alt="Screenshot 2026-07-06 115642" src="https://github.com/user-attachments/assets/21d0bd3e-8bcb-4877-92c2-78c44baff116" />
<img width="2364" height="1542" alt="D-Home" src="https://github.com/user-attachments/assets/7ac82c34-a506-4671-a901-b82ff874bbf2" />


---

## Doctor List Page

![Doctor]<img width="2346" height="1524" alt="D-list" src="https://github.com/user-attachments/assets/50756283-5be2-443f-9d74-0e8357f93e8f" />

<img width="2828" height="1540" alt="Dlist2" src="https://github.com/user-attachments/assets/54e8d5fc-bba7-4688-83da-1f252d1e0514" />

---

## Patient List Page

![Patient]<img width="2840" height="1538" alt="Screenshot 2026-07-06 115757" src="https://github.com/user-attachments/assets/8264edc6-2b77-4323-b285-cd63c32ccdef" />


---

## Appointment Page

![Appointment]<img width="2824" height="1524" alt="image" src="https://github.com/user-attachments/assets/ec79545b-b0fa-4e20-92af-3c6cde6f6bfa" />
<img width="2846" height="1540" alt="AppointmentList" src="https://github.com/user-attachments/assets/9e9db10d-4273-4e1c-8e71-5c5a11789037" />


---

## Specializations View 

![Specializations]<img width="2830" height="1532" alt="specialization" src="https://github.com/user-attachments/assets/bb21d0ed-24b6-40bc-b53b-0f3d67706b4e" />


---

## Patient Dashboard

![Patient Dashboard]<img width="2838" height="1534" alt="PataientDeshboard" src="https://github.com/user-attachments/assets/e8655213-18c1-49bc-8524-9426157bece6" />


---

## Admin Dashboard

![Admin Dashboard]<img width="2842" height="1562" alt="D_adminDesh" src="https://github.com/user-attachments/assets/18d9e188-8330-4455-9d21-a705870768c0" />


---

# ✨ Key Features

## 👨‍⚕️ Patient Portal

- Secure Registration & Login
- Search Doctors
- Book Appointments
- Online Payment
- Appointment History
- Payment History
- Profile Management
- Download Appointment Details
- Responsive Dashboard

---

## 🩺 Doctor Portal

- Doctor Dashboard
- Manage Schedule
- View Patient Information
- Accept/Reject Appointments
- Appointment Status Update
- Consultation History
- Earnings Overview

---

## 🛡 Administrator Portal

- Dashboard Analytics
- Manage Doctors
- Manage Patients
- Manage Departments
- Appointment Management
- Payment Monitoring
- User & Role Management
- Reports & Statistics

---

# 🔒 Security Features

- ASP.NET Core Identity
- Role-Based Authorization
- Authentication Cookies
- Password Hashing
- CSRF Protection
- Secure Session Management
- Input Validation
- Exception Handling

---

# 💳 Online Payment

Supports secure online payment integration.

Features include

- Payment Verification
- Transaction History
- Payment Status
- Refund Ready Architecture

---

# 🏗 System Architecture

```
Presentation Layer
       │
ASP.NET MVC Views
       │
Controllers
       │
Business Logic
       │
Entity Framework Core
       │
SQL Server Database
```

---

# 🛠 Technology Stack

| Category | Technology |
|-----------|------------|
| Framework | ASP.NET Core MVC |
| Language | C# |
| ORM | Entity Framework Core |
| Database | SQL Server |
| Authentication | ASP.NET Core Identity |
| Authorization | Role-Based Access |
| Frontend | HTML5, CSS3, Bootstrap, JavaScript |
| Payment | Online Payment Gateway |
| IDE | Visual Studio 2022 |

---

# 📂 Project Structure

```
DoctorAppointmentSystem

├── Controllers
├── Models
├── Views
├── Data
├── Services
├── Repositories
├── ViewModels
├── Areas
│   ├── Admin
│   ├── Doctor
│   └── Patient
├── Middleware
├── Migrations
├── wwwroot
│   ├── css
│   ├── js
│   ├── images
│   └── uploads
├── appsettings.json
├── Program.cs
└── README.md
```

---

# 📸 Application Preview

| Home | Doctors |
|------|---------|
| ![](screenshots/home.png) | ![](screenshots/doctors.png) |

| Appointment | Payment |
|-------------|---------|
| ![](screenshots/appointment.png) | ![](screenshots/payment.png) |

| Patient Dashboard | Admin Dashboard |
|-------------------|-----------------|
| ![](screenshots/patient-dashboard.png) | ![](screenshots/admin-dashboard.png) |

---

# 🚀 Getting Started

### Clone Repository

```bash
git clone https://github.com/yourusername/DoctorAppointmentSystem.git
```

### Restore Packages

```bash
dotnet restore
```

### Update Database

```bash
dotnet ef database update
```

### Run Application

```bash
dotnet run
```

---

# ⚙ Configuration

Configure the following inside **appsettings.json**

- SQL Server Connection String
- Payment Gateway Keys
- Email Settings
- Application URLs

---

# 📡 API Overview

## Authentication

- Register
- Login
- Logout

## Doctors

- Get Doctors
- Doctor Details

## Appointments

- Book Appointment
- Cancel Appointment
- Appointment History

## Payments

- Create Payment
- Verify Payment
- Payment Status

---

# 📊 Dashboard Features

✅ Appointment Analytics

✅ Revenue Overview

✅ Doctor Performance

✅ Patient Statistics

✅ Payment Reports

---

# 🌐 Deployment

Deploy easily on

- Microsoft Azure
- IIS
- Docker
- Windows Server
- SmarterASP.NET

Database

- Microsoft SQL Server

---

# 🔮 Future Improvements

- Video Consultation
- AI Doctor Recommendation
- Email Notifications
- SMS Alerts
- Electronic Medical Records
- Prescription Management
- Laboratory Module
- Pharmacy Module
- Multi-language Support
- Dark Mode

---

# 👨‍💻 Developer

**Ashikur Rahman**

GitHub • LinkedIn • Portfolio

---

<div align="center">

### ⭐ If you like this project, please give it a Star!

Made with ❤️ using ASP.NET Core MVC

</div>
