# 🎓 CampusConnect

### A Full-Stack Campus Management Platform

CampusConnect is a full-stack web application designed to simplify campus activities by bringing **students, clubs, faculty, and administrators** onto a single platform.

The platform provides event management, student registrations, QR-based attendance, certificates, notifications, role-based dashboards, and secure authentication.

---

## 🚀 Features

### 👨‍🎓 Student Portal

* Create and manage student accounts
* Browse upcoming campus events
* Register for events
* View registered events
* Scan QR codes for attendance
* Track attendance
* Receive notifications
* Access and download certificates

### 🏫 Club & Event Management

* Create and manage clubs
* Create campus events
* Manage event registrations
* Generate event QR codes
* Track participant attendance
* Manage event information

### 📊 Role-Based Dashboards

Different dashboards are provided according to the user's role:

* **Student** – Events, registrations, attendance and certificates
* **Admin / Club Leader** – Clubs, events, registrations and attendance
* **Faculty** – Campus-wide monitoring and analytics
* **Super Admin** – Users, clubs, approvals and platform management

### 📱 QR-Based Attendance

* Generate a unique QR code for an event
* Students scan the QR code to mark attendance
* Attendance is linked to the registered student
* Admins can monitor attendance

### 🏆 Certificate Generation

* Certificates can be generated after successful event participation
* Certificates are available as downloadable PDF files
* Designed to reduce manual certificate management

### 🔔 Notifications

* Event updates
* Registration updates
* Approval/rejection notifications
* Read/unread notification status

### 🔐 Authentication & Security

* JWT-based authentication
* Protected routes
* Role-based authorization
* Google OAuth
* GitHub OAuth
* Secure session handling

---

## 🛠️ Tech Stack

### Frontend

* React
* Vite
* React Router
* Tailwind CSS
* Framer Motion
* Recharts
* TanStack React Query
* Axios

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT
* Passport.js

### Additional Services

* Cloudinary — Image uploads
* PDFKit — PDF certificate generation
* QR Code — Attendance system

### Deployment

* Vercel
* MongoDB Atlas
* Cloudinary

---

## 📂 Project Structure

```text
CampusConnect/
│
├── client/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── pages/
│   │   ├── services/
│   │   └── App.jsx
│   │
│   ├── public/
│   └── package.json
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── package.json
│
└── README.md
```

---

## 🔄 Application Flow

```text
User Registration
       ↓
Authentication
       ↓
Role Identification
       ↓
 ┌─────┼─────┬──────────┐
 ↓     ↓     ↓          ↓
Student Admin Faculty Super Admin
 ↓      ↓      ↓          ↓
Events  Clubs  Analytics  Management
 ↓      ↓
Register Events
 ↓
QR Attendance
 ↓
Certificate
```

---

## 🔑 Main API Routes

| Method | Endpoint                            | Purpose                     |
| ------ | ----------------------------------- | --------------------------- |
| POST   | `/api/auth/register`                | Register a user             |
| POST   | `/api/auth/login`                   | Login                       |
| GET    | `/api/events`                       | Get events                  |
| POST   | `/api/events`                       | Create an event             |
| GET    | `/api/registrations/my`             | Get student's registrations |
| PUT    | `/api/registrations/attendance/:id` | Update attendance           |
| POST   | `/api/attendance/generate-qr`       | Generate event QR           |
| POST   | `/api/attendance/scan`              | Scan QR and mark attendance |
| POST   | `/api/certificates/generate`        | Generate certificate        |
| GET    | `/api/stats/student`                | Student statistics          |
| GET    | `/api/stats/admin`                  | Admin statistics            |

> The available routes may change as the project evolves.

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/CampusConnect.git

cd CampusConnect
```

### 2. Setup Backend

```bash
cd server

npm install
```

Create a `.env` file inside the `server` directory.

```env
MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret
JWT_EXPIRE=30d

CLOUDINARY_CLOUD_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

GITHUB_CLIENT_ID=your_github_client_id
GITHUB_CLIENT_SECRET=your_github_client_secret

CLIENT_URL=http://localhost:5173

SESSION_SECRET=your_session_secret
```

Start the backend:

```bash
npm run dev
```

---

### 3. Setup Frontend

Open another terminal:

```bash
cd client

npm install
```

Create a `.env` file:

```env
VITE_API_URL=http://localhost:5000
```

Start the frontend:

```bash
npm run dev
```

The application will be available at:

```text
http://localhost:5173
```

---

## 🔒 Environment Variables

Never commit your `.env` files to GitHub.

Make sure your `.gitignore` contains:

```gitignore
node_modules/
.env
.env.local
dist/
```

For production deployment, configure environment variables directly in your hosting platform.

---

## ☁️ Deployment

The project can be deployed using:

**Frontend**

* Vercel

**Backend**

* Vercel

**Database**

* MongoDB Atlas

**Media Storage**

* Cloudinary

Before deployment, update:

```env
VITE_API_URL=YOUR_DEPLOYED_BACKEND_URL
```

and configure the required backend environment variables in your deployment dashboard.

---

## 🎯 Project Goals

CampusConnect aims to solve common problems faced by educational institutions, such as:

* Manual event registration
* Difficult attendance tracking
* Separate management systems
* Manual certificate generation
* Lack of centralized campus information
* Limited visibility into event participation

The goal is to provide a single platform for managing the complete campus event lifecycle.

---

## 🔮 Future Improvements

Some planned improvements include:

* Real-time communication
* Advanced analytics
* Email notifications
* Event reminders
* Improved certificate customization
* Mobile application
* Attendance reports
* Advanced admin controls
* AI-powered event recommendations

---

## 🤝 Contributing

Contributions are welcome.

```bash
# Fork the repository

# Create a new branch
git checkout -b feature/your-feature

# Commit your changes
git commit -m "Add your feature"

# Push the branch
git push origin feature/your-feature
```

Then open a Pull Request.

---

## 📄 License

This project is licensed under the MIT License.

---

## 👩‍💻 Author

**Saumya Manglani**

Frontend Developer | UI/UX Designer | Full-Stack Developer

---

<div align="center">

### 🎓 CampusConnect

**Connecting students, clubs and campus communities through technology.**

Made with ❤️ using React, Node.js and MongoDB.

</div>
