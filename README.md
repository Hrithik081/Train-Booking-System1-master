
# 🚆 Train Ticket Reservation System

A full-stack **MERN** web application for train ticket booking and management. This platform allows users to search for trains, book tickets, and manage reservations efficiently, with real-time data integration and secure login. Admin users can control train schedules and bookings through a dedicated panel.

---

## 📌 Features

- 🔐 **User Authentication** – Secure signup & login
- 🔍 **Train Search** – Search based on source & destination
- 🎫 **Ticket Booking** – Book tickets with seat selection
- 📋 **Reservation Management** – View & cancel tickets
- 🛠️ **Admin Panel** – Manage trains & monitor reservations
- 📱 **Responsive Design** – Mobile-friendly UI
- ☁️ **MongoDB Atlas Integration** – Cloud-hosted database

---

## 🛠️ Tech Stack

### Frontend
- React.js
- HTML, CSS, JavaScript

### Backend
- Node.js
- Express.js

### Database
- MongoDB (MongoDB Atlas or Localhost)

### Tools & Services
- Visual Studio Code
- Postman
- Git & GitHub
- MongoDB Compass
- Render (for backend deployment)

---

## 📂 Folder Structure

```
Train-Booking-System1/
├── client/              # React frontend
├── server/              # Express backend
│   ├── models/          # MongoDB schemas
│   ├── routes/          # API routes
├── public/              # Static files (if needed)
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js and npm
- Git
- MongoDB Atlas or Localhost

### Installation

1. **Clone the Repository**
   ```bash
   git clone https://github.com/hrithik081/Train-Booking-System1.git
   cd Train-Booking-System1
   ```

2. **Install Backend Dependencies**
   ```bash
   cd server
   npm install
   ```

3. **Install Frontend Dependencies**
   ```bash
   cd ../client
   npm install
   ```

4. **Configure Environment Variables**

   Create a `.env` file in the `server/` directory:
   ```env
   MONGO_URI=your_mongodb_connection_string
   PORT=5000
   ```

   Example values:
   - Local: `mongodb://127.0.0.1:27017/trainDB`
   - Atlas: `mongodb+srv://hrithik:12345@cluster0.kx0aczh.mongodb.net/?retryWrites=true&w=majority`

5. **Run the Application**

   - Start Backend:
     ```bash
     cd server
     npm start
     ```

   - Start Frontend:
     ```bash
     cd client
     npm start
     ```

   Open your browser and visit: [http://localhost:3000](http://localhost:3000)

---

## 🧪 API Endpoints

| Method | Endpoint        | Description               |
|--------|------------------|---------------------------|
| POST   | `/register`      | Register a new user       |
| POST   | `/login`         | User login                |
| GET    | `/trains`        | Get available trains      |
| POST   | `/book`          | Book a ticket             |
| DELETE | `/cancel/:id`    | Cancel a booking          |
| GET    | `/bookings`      | View user bookings        |

Test with tools like **Postman** or Thunder Client.

---

## 🌐 Future Enhancements

- 💳 Payment Gateway Integration
- 📡 Real-Time Train Status
- 📱 React Native Mobile App
- 🤖 Chatbot for Support
- 🌍 Multi-language Support

---

## 👤 Author

**Hrithik V S**  
📧 Email: hrithikvs07@gmail.com  
🔗 GitHub: [@hrithik081](https://github.com/hrithik081)

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
