# 🚀 Event-Booking-Web-App (MERN)

This is a full-stack MERN application that allows users to seamlessly browse, register, and pay natively without any third party tools. It features an administrative dashboard for event organizers to create and manage free and paid events. All bookings can be managed manually by an admin to handle payments directly.

## 🛠️ Tech Stack
- **Frontend:** React.js, Tailwind CSS, react
- **Backend:** Node.js, Express.js
- **Database:** MongoDB, Mongoose
- **Authentication:** JWT (JSON Web Tokens), Bcryptjs
- **Real-time:** Socket.io (for live dashboard updates)

## 🔑 Key Features
* User Authentication  
   > Secure login & registration using JWT and bcrypt.
* 2FA OTP Verification
   > Mandatory email OTP to activate account upon registration or delayed login attempts.
   > Mandatory email OTP to finalize and secure event ticket booking.
* Role-Based Access
   > Admin: Create, edit, and delete events. Confirm/reject booking requests, mark them as Paid or Not Paid. Access restricted to database‑flagged users.
   > User: Browse events, submit ticket booking requests via OTP, view personal dashboard with pending status, and cancel bookings.
* Event Management
   > Create free and paid events with detailed descriptions, external image URLs, dates, categories, and seating capacity.
* Smart Booking System
   * Mandatory 2FA OTP to authorize booking requests.
   * All bookings (free and paid) enter a secure Pending queue for admin verification.
   * Seat availability updates dynamically and prevents overbooking.
* Admin Analytics Dashboard
    >Track live data such as pending requests, total revenue, and confirmed paid clients directly from the admin panel.
* Email Notifications
    >Automated email delivery upon successful booking confirmation using Nodemailer.
* Sleek UI/UX
    >Built with React + Tailwind CSS, enhanced with micro‑interactions for a polished experience.

📊 Dashboard Overview

* The dashboard provides users and admins with live insights:
* Total Events: Number of active events currently live.
* Booking Analytics: Real-time tracking of confirmed vs. pending bookings.
* Live Updates: Instant notifications and data synchronization via Socket.io.

## ⚙️ Installation & Setup
Follow these steps to run the project on your local machine:

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/ajaykumar8787/Event-Booking-Web-App-MERN.git](https://github.com/ajaykumar8787/Event-Booking-Web-App-MERN.git)
   cd Event-Booking-Web-App-MERN

1. Backend Setup: 

        cd server |
    npm install |
    Create a .env file and add your MONGO_URI and JWT_SECRET |
    npm run dev

2.Frontend Setup:

    cd ../client|
    npm install|
    npm run dev
