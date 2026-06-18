# University-Campus-Guide-SRM-AP
This basically a full stack MERN application.in this we can easily access the loaction of srm ap lication spot like cafteria ,blocks,cabins,classrooms,tree spots and etc.we have used real time map navigation in it.
Overview

A Full-Stack MERN (MongoDB, Express.js, React.js, Node.js) application that helps students, faculty, and visitors navigate a university campus efficiently through an interactive map and location management system.

---

## 🚀 Overview

University campuses often contain numerous buildings, departments, laboratories, libraries, and administrative offices that can be difficult to locate, especially for new students and visitors.

The **University Campus Guide** provides an intuitive solution by offering:

* Interactive campus navigation
* Real-time map visualization
* Campus location management
* Secure user authentication
* Searchable campus facilities and landmarks

---

## ✨ Features

### 👤 User Authentication

* User Registration
* User Login
* JWT-based Authentication
* Password Encryption using bcrypt
* Protected Routes

### 🏫 Campus Location Management

* Add new campus locations
* Store building information
* Categorize locations
* Search campus facilities
* View detailed location information

### 🗺️ Interactive Campus Map

* React Leaflet Integration
* OpenStreetMap Support
* Marker-based Location Display
* Interactive Popups
* User Geolocation Detection

### 🔒 Security Features

* JWT Authorization
* Role-Based Access Control
* Protected API Endpoints
* Environment Variable Configuration

### 🔍 Search & Filtering

* Search Campus Locations
* Category-Based Filtering
* Optimized Database Queries

---

## 🛠️ Tech Stack

### Frontend

* React.js
* Vite
* Tailwind CSS
* React Leaflet
* Leaflet
* Framer Motion

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose

### Authentication & Security

* JSON Web Token (JWT)
* bcryptjs

### Development Tools

* Nodemon
* ESLint

---

## 📂 Project Structure

```text
University-Campus-Guide-SRM-AP/
│
├── campus-guide/
│   └── backend/
│       ├── controllers/
│       ├── middleware/
│       ├── models/
│       ├── routes/
│       ├── server.js
│       └── seed.js
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   └── main.jsx
│
├── .gitignore
├── LICENSE
└── README.md
```

---

## ⚙️ Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/SUBHAN45/University-Campus-Guide-SRM-AP.git
cd University-Campus-Guide-SRM-AP
```

### 2️⃣ Backend Setup

```bash
cd campus-guide/backend
npm install
```

Create a `.env` file in the backend directory:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=3000
```

Start the backend server:

```bash
npm start
```

or

```bash
npx nodemon server.js
```

---

### 3️⃣ Frontend Setup

Open a new terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend URL:

```text
http://localhost:5173
```

Backend URL:

```text
http://localhost:3000
```

---

## 📡 API Endpoints

### Authentication

| Method | Endpoint           | Description         |
| ------ | ------------------ | ------------------- |
| POST   | /api/auth/register | Register a new user |
| POST   | /api/auth/login    | Login user          |
| GET    | /api/auth/me       | Get current user    |

### Places

| Method | Endpoint    | Description                     |
| ------ | ----------- | ------------------------------- |
| GET    | /api/places | Retrieve all locations          |
| POST   | /api/places | Add a new location (Admin Only) |

---

## 🗄️ Database Schema

### User Model

```javascript
{
  name: String,
  email: String,
  password: String,
  role: String
}
```

### Place Model

```javascript
{
  name: String,
  description: String,
  category: String,
  location: String,
  lat: Number,
  lng: Number,
  blockName: String,
  floor: String,
  cabinNumber: String,
  createdBy: ObjectId
}
```

---

## 🎯 Use Cases

### Students

* Locate classrooms and lecture halls
* Find laboratories and libraries
* Navigate campus facilities efficiently

### Faculty

* Access office locations
* Manage campus information

### Visitors

* Explore campus buildings
* Locate administrative offices
* Find important campus facilities

---

## 🔮 Future Enhancements

* Route Navigation Between Buildings
* Indoor Navigation Support
* QR Code Integration
* Faculty Directory
* Event Notifications
* Mobile Application
* AI-Powered Campus Assistant
* Dark Mode Support

---

## 📸 Screenshots

Add screenshots of your project here.

```markdown
![Home Page](screenshots/home.png)

![Campus Map](screenshots/map.png)

![Dashboard](screenshots/dashboard.png)
```

---

## 👨‍💻 Author

### Subhan Shaik

Full Stack Developer passionate about building practical web applications using modern technologies.

**GitHub:** https://github.com/SUBHAN45
**LinkedIN:** https://www.linkedin.com/in/subhan-shaik-g45

---

## 📄 License

This project is licensed under the Apache License.

---

## ⭐ Support

If you found this project useful:

* Star the repository ⭐
* Fork the project 🍴
* Contribute improvements 🚀
* Share your feedback 💡

---

**Built with the MERN Stack to simplify campus navigation and improve accessibility for students, faculty, and visitors.**
