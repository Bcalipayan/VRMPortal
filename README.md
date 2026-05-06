Vehicle Registration Management Portal (VRMPortal)

Project Overview

The Vehicle Registration Management Portal (VRMPortal) is a robust, LAN-based system designed to streamline the monitoring and management of vehicle registrations. Developed with a focus on efficiency, data integrity, and user-role segregation, it provides comprehensive functionalities for both administrative staff and external guests. This system aims to automate routine tasks, enhance communication, and provide clear oversight of the vehicle registration process.

Features

•
Vehicle Management: Full Create, Read, Update, and Delete (CRUD) operations for vehicle records. This includes secure file uploads for Certificate of Registration (CR) and Official Receipt (OR) images. The system automatically calculates expiration_date based on registered_date + 3 years, simplifying compliance and tracking.

•
Role-Based Access Control: Implements differentiated access levels:

•
ADMIN: Full control over all system features, including user management, system tools, and activity logs.

•
USER: View-only access to dashboards, vehicle details, search functionalities, and reports. Users can also utilize the internal messenger.



•
Interactive Dashboards & Reporting: Dynamic dashboards display key performance indicators (KPIs) such as total vehicles, claimed plates, on-hand plates, backlog, and records expiring within 60 days. Comprehensive reporting features include detailed Vehicle Summary and Plate Status reports, both offering convenient print and PDF export capabilities.

•
Internal Messaging System: A LAN-based chat system supporting global rooms and 1-to-1 direct messages. It utilizes AJAX polling for real-time communication without the need for a dedicated WebSocket server.

•
Guest Reaction System: A unique feature allowing external guests to view specific vehicle records and engage with them through reactions (e.g., heart, thumbs up, sad). Notifications are seamlessly delivered to internal users. Guest access is securely managed via a guest_company_id.

•
Activity Logging: Meticulous logging of all significant user actions, including login, logout, CRUD operations, and data exports, providing a comprehensive audit trail for administrative oversight.

•
Google Sign-In Integration: Optional secure authentication via Google OAuth 2.0. New Google users are automatically provisioned with the USER role, enhancing user onboarding flexibility.

•
Global Search: A powerful search bar in the top navigation allows users to quickly find vehicles by client name, plate number, MV file, or dealer.

Technology Stack

•
Backend: PHP 7.4+ / 8.x

•
Database: MySQL / MariaDB

•
Frontend: Bootstrap 5.3, Bootstrap Icons, Tailwind CSS (CDN), Vanilla JavaScript

Installation (for XAMPP Environment)

Follow these steps to set up the VRMPortal on a local XAMPP server:

1.
Copy Project Files: Copy the entire car_reg/ folder into your XAMPP htdocs/ directory (e.g., C:\xampp\htdocs\car_reg\).

2.
Start Services: Launch Apache and MySQL from the XAMPP Control Panel.

3.
Create Database:

•
Open http://localhost/phpmyadmin in your browser.

•
Navigate to the Import tab, choose car_reg/sql/car_registration.sql, and click Go to import the database schema and initial data.



4.
Set Default Passwords:

•
Access http://localhost/car_reg/install.php in your browser.

•
Important: For security, delete install.php immediately after this step.



5.
Setup Reaction System:

•
Access http://localhost/car_reg/fix_database.php in your browser.

•
Confirm that all necessary tables for the reaction system are created.

•
Important: For security, delete fix_database.php immediately after this step.



6.
Access Application: Open http://localhost/car_reg/ in your browser to access the VRMPortal.

Default Accounts

Username
Password
Role
admin
password123
ADMIN
user
password123
USER




Google Sign-In (Optional )

To enable Google Sign-In:

1.
Create OAuth 2.0 credentials at Google Cloud Console.

2.
Set the authorized redirect URI to: http://localhost/car_reg/google_callback.php.

3.
Edit config/db.php and populate GOOGLE_CLIENT_ID and GOOGLE_CLIENT_SECRET with your credentials.

4.
The "Continue with Google" button will become active on the login page. New Google users are auto-provisioned with the USER role and can be promoted to ADMIN manually in the database if needed.

Project Structure

Plain Text


car_reg/
├── index.php                   # Router → login or dashboard
├── login.php                   # Sign-in page
├── logout.php
├── install.php                 # Run ONCE, then delete
├── fix_database.php            # Setup reaction tables, then delete
├── google_callback.php         # OAuth callback
├── config/db.php               # DB credentials + Google OAuth config
├── includes/
│   ├── auth.php                # Session/login helpers
│   ├── log.php                 # Activity log helper
│   ├── header.php              # Sidebar + topbar layout
│   ├── reaction_bell.php       # Notification bell component
│   └── footer.php
├── pages/
│   ├── dashboard.php
│   ├── vehicles.php            # List + search
│   ├── vehicle_form.php        # Add / Edit (admin )
│   ├── vehicle_view.php        # Detail page
│   ├── vehicle_delete.php      # (admin)
│   ├── report_summary.php
│   ├── report_plate.php
│   ├── activity_log.php        # (admin)
│   ├── tools.php
│   └── messenger.php
├── api/
│   ├── messages.php            # Messenger AJAX endpoint
│   ├── reactions.php           # Reaction system endpoint
│   ├── notifications.php       # Notification system endpoint
│   └── export_vehicles_csv.php
├── assets/css/app.css
├── assets/js/app.js
├── uploads/cr/  uploads/or/    # CR / OR image uploads
├── sql/car_registration.sql    # Schema + seed data
└── sql/reaction_system.sql     # Reaction system schema



Contributing

Contributions are welcome! Please feel free to fork the repository, make your changes, and submit a pull request. For major changes, please open an issue first to discuss what you would like to change.

License

This project is open-sourced under the MIT License. See the LICENSE file for more details. (Note: A LICENSE file is not included in the provided zip, but it's good practice to add one.)




