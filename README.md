🚗 NomotiX — Premium Car Service & Breakdown Assistance Platform










NomotiX is a modern automotive service platform designed to simplify car maintenance, service booking, and emergency breakdown assistance.

The platform connects vehicle owners with trusted service providers, offering real-time assistance, secure payments, and a premium user experience powered by modern web technologies.

📌 Project Overview

Managing vehicle services and emergency breakdown situations can be stressful and time-consuming. NomotiX addresses this problem by providing a centralized platform where users can:

Manage their vehicles digitally

Schedule maintenance services easily

Request immediate breakdown assistance

Make secure online payments

Track service requests efficiently

The system is designed with scalability, security, and usability in mind, making it suitable for modern automotive service ecosystems.

🚀 Key Features
🚗 Vehicle Management

Add and manage multiple vehicles

Store vehicle specifications and details

Track service history

🛠️ Service Booking System

Browse available automotive services

Schedule service appointments

Real-time service request tracking

Seamless booking workflow

🚨 Emergency Breakdown Assistance

Broadcast emergency requests

Locate nearby service providers

Rapid response support during vehicle failures

💳 Secure Payment Integration

Razorpay payment gateway

Safe and secure transactions

Digital payment confirmation and tracking

🔐 Authentication & Security

Secure Login & Signup

Email verification system

JWT-based authentication

Password encryption using BcryptJS

📱 Responsive User Experience

Fully responsive design

Optimized for desktop, tablet, and mobile devices

Smooth user interface interactions

✨ Premium UI & Animations

Elegant UI design

Smooth transitions using GSAP animations

Modern design powered by Tailwind CSS

🛠️ Tech Stack
Frontend

Framework: React.js (Vite)

State Management: Redux Toolkit & React-Redux

Styling: Tailwind CSS & custom responsive CSS

Animations: GSAP (GreenSock Animation Platform)

Icons: Lucide React & React Icons

Maps & Location: React Leaflet

Backend

Runtime: Node.js

Framework: Express.js

Database: MongoDB with Mongoose ODM

Authentication: JWT (JSON Web Tokens)

Password Security: BcryptJS

Payments: Razorpay API

Communication: Nodemailer for email verification and notifications

📦 Getting Started
Prerequisites

Before running the project, make sure you have:

Node.js (v16 or higher)

MongoDB Atlas account or local MongoDB installation

Razorpay account for payment integration

⚙️ Installation
1️⃣ Clone the Repository
git clone https://github.com/Rahul-gits/Nomotix.git
cd Nomotix
2️⃣ Backend Setup

Navigate to backend directory:

cd backend
npm install

Create a .env file in the backend folder and add:

MONGO_URI=your_mongodb_uri
JWT_SECRET=your_jwt_secret
PORT=5001

RAZORPAY_KEY_ID=your_razorpay_id
RAZORPAY_KEY_SECRET=your_razorpay_secret

Additional environment variables may be required for:

Nodemailer

Cloudinary (if image uploads are used)

3️⃣ Frontend Setup
cd ../frontend
npm install
▶️ Running the Application
Start Backend Server
cd backend
npm run dev
Start Frontend Server
cd frontend
npm run dev

The application will be available at:

http://localhost:5173
📂 Project Structure
Nomotix/

├── backend/                  # Express.js backend
│
│   ├── models/               # MongoDB schemas
│   ├── routes/               # API routes
│   ├── controllers/          # Business logic
│   └── server.js             # Backend entry point
│
├── frontend/                 # React application
│
│   ├── src/
│   │
│   │   ├── components/       # Reusable UI components
│   │   ├── redux/            # Redux store & slices
│   │   ├── App.jsx           # Main routing
│   │   └── main.jsx          # Application entry point
│
│   └── vite.config.js        # Vite configuration
│
└── README.md                 # Project documentation
🎯 Future Improvements

Mobile application (Android & iOS)

Real-time mechanic tracking

AI-powered vehicle diagnostics

Service provider rating system

Push notifications

Vehicle maintenance reminders

👨‍💻 Repository Owner

Rahul Gunda

B.Tech — Computer Science and Business Systems
RVR & JC Engineering College (2023 – 2027)

💡 Interested in Full Stack Development, AI Systems, and Intelligent Applications

🔗 Connect With Me

GitHub
https://github.com/Rahul-gits

Email
rahulgunda206@gmail.com

LinkedIn
https://www.linkedin.com/in/rahul-gunda

⭐ Support the Project

If you found this project useful:

⭐ Star the repository

🍴 Fork the project

🛠 Contribute improvements

📢 Share with others
