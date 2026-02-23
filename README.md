# 🎮 Real-Time Multiplayer Tic-Tac-Toe

A real-time multiplayer Tic-Tac-Toe game built using **React**, **Node.js**, and **Socket.io**.

Players can join the same room using a room code and play against each other in real-time from two browser tabs or devices.

---

## 🚀 Features

- Create and join game rooms using a room code  
- Real-time synchronization using WebSockets  
- Automatic player symbol assignment (X / O)  
- Alternate turn-based gameplay  
- Prevent invalid moves  
- Detect winner  
- Detect draw  
- Restart game functionality  
- Waiting message until second player joins  
- Personalized win/lose message  

---

## 🛠 Tech Stack

### Frontend
- React  
- Socket.io Client  

### Backend
- Node.js  
- Express  
- Socket.io  

---

## 📂 Project Structure

```
tic-tac-toe/
│
├── client/
│   ├── src/
│   │   ├── App.js
│   │   ├── Game.js
│   │   ├── socket.js
│
├── server/
│   ├── server.js
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```
git clone <your-repository-link>
cd tic-tac-toe
```

---

### 2️⃣ Install Backend Dependencies

```
cd server
npm install
```

Start the backend server:

```
node server.js
```

Server runs on:

```
http://localhost:5000
```

---

### 3️⃣ Install Frontend Dependencies

Open a new terminal:

```
cd client
npm install
npm start
```

Frontend runs on:

```
http://localhost:3000
```

---

## 🎯 How to Play

1. Open `http://localhost:3000` in two browser tabs.
2. Enter the same room code in both tabs.
3. First player becomes **X**.
4. Second player becomes **O**.
5. X starts first.
6. Game updates in real-time.
7. Winner or draw is displayed automatically.
8. Click **Restart** to play again.

---

## 🔄 Game Logic Overview

Each room maintains:

- Players  
- Board state  
- Current turn  
- Winner  

The server validates:

- Turn order  
- Invalid moves  

All updates are broadcast instantly to both players.

---

## 📌 Future Improvements

- Player names  
- Score tracking  
- Better UI styling  
- Auto-generated room codes  
- Online deployment  

---

## 👩‍💻 Author

Developed as part of a Web Developer assignment.

---

## 📄 License

This project is for educational and assignment purposes.