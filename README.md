NMIMS Lost & Found Portal 🎒🔍
A full-stack web application designed to help students and faculty at Narsee Monjee Institute of Management Studies (NMIMS) report lost items and recover found belongings across campus.

This project streamlines the recovery process by replacing manual security logs with a dynamic, searchable digital database.

🚀 Features
Secure Authentication: SAP ID-based login/registration system with password hashing (Bcrypt).

Role-Based Access: Separate dashboards for Students (reporting/viewing) and Admins (management/logs).

Image Uploads: Students can upload photos of found items to make identification easier.

Real-time Tracking: Categorize items as "Lost" or "Found" with real-time status updates (Active/Resolved).

Security Logs: Backend utility to log all user actions (Login, Logout, Reports) for campus safety.

Responsive UI: A clean, mobile-friendly interface built with Tailwind CSS and EJS.

🛠️ Tech Stack
Frontend: EJS (Embedded JavaScript), Tailwind CSS, JavaScript (ES6+)

Backend: Node.js, Express.js

Database: MySQL (Relational Schema)

Tools: Multer (File Uploads), Bcrypt (Security), Express-Session (Auth)

📂 Project Structure
Plaintext
├── config/             # Database connection logic
├── middleware/         # Auth guards and security checks
├── public/             # Static assets (CSS, Images, Uploads)
├── routes/             # Express routes (Auth, Student, Admin)
├── views/              # EJS templates (HTML UI)
├── app.js              # Entry point of the application
└── .env                # Environment variables (DB Credentials)
⚙️ Installation
Clone the repository:

Bash
git clone https://github.com/yourusername/nmims-lost-found.git
cd nmims-lost-found
Install dependencies:

Bash
npm install
Database Setup:

Create a MySQL database named nmims_portal.

Import the provided SQL schema (found in database.sql or provided in docs).

Environment Variables:

Create a .env file in the root directory.

Add your credentials:

Plaintext
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=nmims_portal
SESSION_SECRET=your_random_secret
Run the server:

Bash
node app.js
Open http://localhost:3000 in your browser.

🔒 Security Implementation
To ensure student data privacy, this project implements:

Password Hashing: Utilizing bcryptjs with a salt round of 12.

SQL Injection Prevention: Using prepared statements via mysql2/promise.

Session Security: httpOnly cookies and session destruction on logout.

📄 License
Distributed under the MIT License. See LICENSE for more information.
