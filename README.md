STEP 1: Setup MySQL Database

Open MySQL Workbench (or any MySQL client)
Open the file database.sql
Run the entire file (Ctrl+Shift+Enter)
This creates the database, tables, and seed data


STEP 2: Configure Environment

Open backend/.env
Change DB_PASSWORD to your MySQL root password:

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=YOUR_MYSQL_PASSWORD_HERE
DB_NAME=hostelims
JWT_SECRET=hostelims_super_secret_key_2024
PORT=5000

STEP 3: Install Dependencies
Open a terminal in VSCode and run:
bashcd backend
npm install

STEP 4: Initialize Admin Password
After starting the server, run this ONCE to set up passwords:
Open browser: http://localhost:5000/api/auth/setup
This sets:

Admin: admin / admin123
Students: roll_number / student123


STEP 5: Start the Server
bashcd backend
npm start
You should see:
✅ MySQL connected successfully!
✅ HostelIMS server running on http://localhost:5000

STEP 6: Open the App
Go to: http://localhost:5000
Admin Login:

Username: admin
Password: admin123

Student Login:

Roll Number: S001
Password: student123

Features
Admin Portal:

Dashboard with live stats (students, rooms, revenue, complaints)
Staff management (add/edit/delete)
Room management (add/edit/delete, status tracking)
Student management (add/edit/delete, search/filter)
Payment management (add, mark paid, filter by status)
Complaint management (update status, assign to staff)

Student Portal:

Register & Login
Dashboard with personal summary
Book available rooms
View payment history
Submit & view complaints
Edit personal profile
