# 🩺 Crucial Need: Prenatal Health Care Monitoring

**Prenatal Health Care Monitoring** is a comprehensive web-based platform designed to bridge the communication gap between expecting mothers and doctors. Built as my **BE Major Project (Group 38)** across two academic semesters, this system provides a secure, role-based environment for managing prenatal health records, real-time doctor-patient communication, and appointment tracking.

## 🚀 Key Features

* **⌚ Wearable IoT Integration**: The platform connects with a custom wearable device equipped with **ECG Sensors** and an **Arduino/Raspberry Pi** microcontroller to continuously monitor fetal heart rates and transmit real-time electrical signals via Bluetooth/Wi-Fi.
* **🤖 Gen AI Anomaly Detection**: Integrates advanced AI models (LSTM/CNN) to process the raw ECG signals, predict potential health issues, and instantly alert healthcare providers if an anomaly is detected.
* **👩‍⚕️ Triple Role Architecture**: 
  * **Mothers**: Can view their health history, check upcoming appointments, and message their assigned doctors in real-time.
  * **Doctors**: Can monitor patient lists, update medical profiles, and respond to patient queries instantly.
  * **Admin**: System oversight and management.
* **💬 Real-Time Chat System**: Direct messaging interface (chatDoctor.jsp / chatMother.jsp) that allows expecting mothers to ask critical questions and receive immediate feedback without needing an in-person visit.
* **📅 Appointment & History Tracking**: Dedicated portals for scheduling appointments and maintaining a digital history of the pregnancy journey.
* **🔒 Secure Authentication**: Robust login and signup systems isolated by user role.

## 🛠️ Technology Stack

* **Hardware & IoT:** ECG Sensors, Arduino / Raspberry Pi, Bluetooth/Wi-Fi Modules
* **AI & Processing:** LSTM / CNN Models (Gen AI anomaly detection), Python
* **Frontend:** HTML, CSS, JavaScript, JSP (JavaServer Pages)
* **Backend:** Java
* **Database:** MySQL (JDBC Connection)
* **Server:** Apache Tomcat (or equivalent Servlet Container)

## 📁 Repository Structure

The development of this project was split across two semesters:

* **/sem7**: Contains the initial project synopsis, planning documents, and the Semester 7 Final Report.
* **/Sem8**: Contains the complete source code (/code), the final comprehensive Semester 8 Report, presentation videos, and the Pradarshini certificates.

## ⚙️ Setup & Installation

1. **Clone the Repository:**
   `ash
   git clone https://github.com/kalpanagurnani11/Crucial-Need-Prenatal-Health-Care-Monitoring.git
   `
2. **Database Configuration:**
   * Ensure MySQL is running locally on port 3306.
   * Create a database named health_monitoring.
   * Update the credentials in Sem8/code/db.jsp if your local MySQL username/password differs from the defaults (oot / bc123).
3. **Deployment:**
   * Deploy the /Sem8/code directory to your preferred Java web server (e.g., Apache Tomcat).
   * Navigate to index.jsp to access the application portal.

## 🏆 Academics
This repository serves as the official submission for our BE Major Project. 
* **Synopsis & Sem 7 Report**: Completed Oct 2024.
* **Implementation & Final Defense**: Completed Apr 2025.
