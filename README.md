# 🏥 H.care: Hospital Appointment Management System

A **Java Swing desktop application** that lets patients book doctor appointments, and lets doctors and hospital management handle them, all from one place.

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/GUI-Java_Swing-5382A1?style=flat-square)
![OOP](https://img.shields.io/badge/Concepts-OOP-blueviolet?style=flat-square)

---

## ✨ Features

- 🏠 **Home page** with hospital information and departments
- 📝 **Sign Up** and **Log In** with phone number & password
- 👥 **3 user roles** chosen at login: **Patient**, **Doctor**, **Management (Admin)**
- 🔑 **Forgot Password** screen
- 🩺 **Departments:** Cardiology, Neurology, Orthopedic, Urology
- 📅 **Book appointments** by selecting a doctor, date and time
- ❌ **Cancel / delete** appointments
- 📊 **Separate dashboards** for patients, doctors and management
- 📋 Management can view all appointments in a **table view**
- 💾 **File-based storage**: users, doctors and appointments are saved in text files

## 🧱 Project Structure

```
H.care/
├── Start.java          → Entry point (opens the Home page)
├── Entity/             → Data & logic classes
│   ├── User.java
│   ├── Doctor.java
│   ├── Admin.java
│   └── Management.java  (extends Admin)
├── GUI/                → All Swing screens
│   ├── HomePage, LogIn, SignUp, ForgetPassword
│   ├── UserDashboard, DoctorDashboard, ManagementDashboard
│   ├── Appoinment, UserAppointment
│   └── Cardiology, Neurology, Orthopedic, Urology
├── Data/               → Text-file database
└── Image/              → Icons and UI images
```

## 🧠 Concepts Used

- **Object-Oriented Programming:** classes, inheritance (`Management extends Admin`), encapsulation
- **Java Swing:** `JFrame`, `JPanel`, `JButton`, `JComboBox`, `JTable`, event handling with `ActionListener`
- **File I/O:** `FileReader`, `BufferedReader`, `BufferedWriter`, `Scanner`
- **Package structure:** separate `Entity` and `GUI` layers

## ▶️ How to Run

Requires **Java JDK 8+**.

```bash
cd H.care
javac Start.java
java Start
```

## 👨‍💻 Author

**Md. Ashiq Bin Hamid**, CSE @ AIUB
[GitHub](https://github.com/Ashiq-D) · [LinkedIn](https://www.linkedin.com/in/ashiqbinhamid/)
