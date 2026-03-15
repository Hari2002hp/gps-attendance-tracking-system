** 📍 GPS Attendance Tracking System

    📖 Project Description

        The GPS Attendance Tracking System is a web-based application developed to 
        simplify and automate the attendance process using location tracking.

        This system allows users to mark their attendance only when they 
        are within a predefined geographic location.

        The administrator sets the latitude and longitude coordinates, and 
        users can mark their attendance only if they are within the allowed location.
        The system records the attendance along with date and time,
        and displays the records in a table for tracking purposes.

    🛠 Technologies Used
        🐍 Python
        🌐 Django
        🗄 MySQL
        🧱 HTML
        🎨 CSS
        ⚡JavaScript

    ✨ Features
        🔐 Secure user login system
        📍 GPS based attendance validation
        📌 Attendance can only be marked within the specified location
        ⏱ Automatic recording of attendance with date and time
        📊 Attendance records displayed in table format
        ⚙ Admin panel to manage users

    ⚙ How the System Works
        1.The administrator creates user accounts.
        2.The admin sets the latitude and longitude location.
        3.Users log in using their credentials.
        4.If the user is within the allowed location, they can mark attendance.
        5.The system stores attendance with date and time.
        6.Attendance records are displayed in a table.

    🚀Installation and Setup

        Follow the steps below to run the project locally.

            Step 1: Activate Virtual Environment
            env\Scripts\activate

            Step 2: Make Migrations
            python manage.py makemigrations

            Step 3: Apply Migrations
            python manage.py migrate

            Step 4: Run the Server
            python manage.py runserver

            After running the server, open your browser and go to:
            http://127.0.0.1:8000

    👨‍💻Create Admin User

        - Create a superuser to access the Django admin panel.
        python manage.py createsuperuser
        Enter username, email, and password when prompted.

        - Then open the admin panel:
        http://127.0.0.1:8000/admin
        Login using the superuser credentials.

    🧪 Testing the System
        1️⃣Login to the Admin Panel.
        2️⃣Create a new User Account.
        3️⃣Provide login credentials to the user.
        4️⃣Login as the user.
        5️⃣If the user is within the specified location, attendance can be marked.
        6️⃣Attendance will be recorded and shown in the table with date and time.
    
    