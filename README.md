# University-Campus-Guide-SRM-AP
This basically a full stack MERN application.in this we can easily access the loaction of srm ap lication spot like cafteria ,blocks,cabins,classrooms,tree spots and etc.we have used real time map navigation in it.
Overview

University campuses often contain multiple buildings, departments, offices, laboratories, libraries, and student facilities that can be difficult to locate, especially for new students and visitors.

The University Campus Guide solves this problem by providing:

Interactive campus navigation
Real-time map visualization
Location information management
User authentication and authorization
Searchable campus landmarks and facilities
✨ Features
👤 User Authentication
User Registration
User Login
Password Hashing using bcrypt
JWT-based Authentication
Protected Routes
🏫 Campus Location Management
Add campus locations
Store building details
Categorize places
Search locations
View detailed information
🗺️ Interactive Map
Built with Leaflet Maps
Marker-based location visualization
User location detection
Clickable location markers
Popup information display
🔒 Role-Based Access Control
Admin-only location creation
Secure API endpoints
Protected campus data management
🔍 Search & Filtering
Search campus places
Filter by categories
Pagination support
Optimized database queries
🛠️ Tech Stack
Frontend
React.js
Vite
React Leaflet
Leaflet
Framer Motion
Tailwind CSS
Backend
Node.js
Express.js
MongoDB
Mongoose
Authentication & Security
JSON Web Token (JWT)
bcryptjs
Development Tools
Nodemon
ESLint
📂 Project Structure
University-Campus-Guide/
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
│   │
│   └── package.json
│
└── README.md
🗃️ Database Schema
User
{
  name,
  email,
  password,
  role
}
Place
{
  name,
  description,
  category,
  location,
  lat,
  lng,
  blockName,
  floor,
  cabinNumber,
  createdBy
}
⚙️ Installation
1. Clone Repository
git clone https://github.com/yourusername/university-campus-guide.git
cd university-campus-guide
2. Backend Setup
cd campus-guide/backend
npm install

Create a .env file:
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=3000

Run backend:

node server.js

Or with Nodemon:

npx nodemon server.js
3. Frontend Setup

Open another terminal:

cd frontend
npm install
npm run dev

Frontend runs at:

http://localhost:5173

Backend runs at:

http://localhost:3000
📡 API Endpoints
Authentication
Method	Endpoint	Description
POST	/api/auth/register	Register user
POST	/api/auth/login	Login user
GET	/api/auth/me	Get current user
Places
Method	Endpoint	Description
GET	/api/places	Get all places
POST	/api/places	Create place (Admin only)
🗺️ Map Functionality

The application uses React Leaflet and OpenStreetMap to provide:

Campus visualization
Building markers
User geolocation
Interactive popups
Location selection
🔐 Security Features
Password encryption using bcrypt
JWT token authentication
Protected API routes
Role-based authorization
Environment variable protection
🎯 Use Cases
Students
Find classrooms
Locate laboratories
Navigate campus facilities
Discover academic departments
Faculty
Access office locations
Manage campus information
Visitors
Navigate unfamiliar campus areas
Locate administrative offices
Find important buildings quickly
📈 Future Enhancements
Route navigation between locations
QR code integration
Campus event notifications
Faculty directory
Dark mode support
Mobile application
AI-powered campus assistant
Indoor navigation support
📸 Screenshots

Add screenshots here:

![Landing Page](screenshots/landing.png)

![Campus Map](screenshots/map.png)

![Dashboard](screenshots/dashboard.png)
🤝 Contributors
SUBHAN SHAIK — Project Developer
📄 License

This project is developed for educational and academic purposes.

⭐ Support

If you found this project useful:

Star the repository
Fork the project
Contribute improvements
Share feedback
