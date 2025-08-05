# 🎮 NexGen Arcade

Live Demo 👉 [https://fyp-nex-gen-arcade.vercel.app](https://fyp-nex-gen-arcade.vercel.app)

**NexGen Arcade** is a modern web-based arcade platform that delivers a nostalgic yet sleek experience of classic and contemporary games. Built as a final year project, it integrates real-time multiplayer support, a dynamic UI/UX, and a seamless game-launching interface for users of all ages.

---

## 🚀 Features

* 🎮 Variety of classic and casual arcade games
* 👥 Real-time multiplayer matchmaking (powered by Socket.IO)
* 🧑‍💻 Admin panel for dynamic game and user management
* 🪪 Secure user authentication and session handling
* 💬 Built-in in-game chat functionality
* 📱 Fully responsive design for all screen sizes

---

## 🧑‍💻 Tech Stack

| Frontend     | Backend            | Additional Services    |
| ------------ | ------------------ | ---------------------- |
| React.js     | Node.js + Express  | Vercel (Deployment)    |
| Tailwind CSS | MongoDB (Mongoose) | Socket.IO (Real-Time)  |
| React Router | JWT Authentication | Cloudinary (Media CDN) |

---

## 📁 Project Structure

```bash
FYP-NexGen-Arcade/
├── client/                  # React frontend
│   ├── public/
│   └── src/
│       ├── assets/
│       ├── components/
│       ├── pages/
│       ├── routes/
│       └── App.jsx
├── server/                  # Express backend
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   └── server.js
└── README.md
```

---

## ⚙️ Getting Started

### Prerequisites

* Node.js v18 or above
* MongoDB instance (local or cloud-based)

### Installation

```bash
# Clone the repository
$ git clone https://github.com/musamaakhtar-tech/FYP-NexGen-Arcade.git
$ cd FYP-NexGen-Arcade

# Install backend dependencies
$ cd server
$ npm install

# Install frontend dependencies
$ cd ../client
$ npm install
```

### Environment Variables

Create a `.env` file in the `server` directory with the following values:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
CLOUDINARY_URL=your_cloudinary_url
```

---

### Running Locally

```bash
# Start the backend server
$ cd server
$ npm run dev

# Start the frontend
$ cd ../client
$ npm start
```

Visit `http://localhost:3000` in your browser.

---

## 👨‍💼 Admin Access

The admin panel is protected by default credentials:

```
Username: admin
Password: admin123
```

> 🔒 Tip: Update these credentials in your database for improved security.

---

## 🎯 Games Included

* Ping Pong
* Tic Tac Toe
* Rock Paper Scissors
* Memory Match

> 🛠️ Additional games can be easily added via the Admin Panel.

---

## 🙌 Credits

* 👨‍💻 Developed by **M. Usama Akhtar**
* 🎓 Supervised by **Dr. Mahfooz Ul Haque**

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 🤝 Contributing

We welcome contributions, feature requests, and bug reports!

1. Fork the repository
2. Create a new feature branch: `git checkout -b feature/YourFeature`
3. Commit your changes: `git commit -m 'Add your feature'`
4. Push to your fork: `git push origin feature/YourFeature`
5. Open a pull request on the main repo

---

## 🌐 Connect With Me

* GitHub: [@musamaakhtar-tech](https://github.com/musamaakhtar-tech)

---

> ⭐ If you enjoyed exploring **NexGen Arcade**, consider starring the repository to show your support!
