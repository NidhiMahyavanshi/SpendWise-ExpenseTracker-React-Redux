# 💰 SpendWise - Expense Tracker

<p align="center">
  <img src="resources/dashboard_page.png" alt="SpendWise Dashboard" width="100%">
</p>

<p align="center">
A modern full-stack expense tracker built with the MERN stack, featuring authentication, account management, analytics, and interactive dashboards.
</p>

---

## ✨ Features

- 🔐 JWT Authentication
- 👤 User Registration & Login
- 💰 Income & Expense Management
- 📝 Add, Edit & Delete Transactions
- 🏦 Multiple Account Management
- 📂 Expense Categories
- 📊 Dashboard Analytics & Charts
- 📱 Responsive User Interface
- 🔄 Redux Toolkit State Management
- 🔒 Secure REST API

---

## 🛠️ Tech Stack

### Frontend
- React.js
- Vite
- Redux Toolkit
- React Router DOM
- TypeScript
- Bootstrap
- React Bootstrap
- SCSS
- Highcharts
- Axios
- Framer Motion
- React Toastify

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- bcryptjs

---

## 📂 Project Structure

```text
SpendWise-ExpenseTracker-React-Redux/
│
├── backend/
├── spend-wise/
├── resources/
├── README.md
└── LICENSE
```

---

## 📸 Screenshots

### Login

![Login](resources/login_page.png)

---

### Dashboard

![Dashboard](resources/dashboard_page.png)

---

### Transactions

![Transactions](resources/transactions_page.png)

---

### Categories

![Categories](resources/categaries_page.png)

---

### Edit Category

![Edit Category](resources/edit_categories.png)

---

### Accounts

![Accounts](resources/account_page.png)

---

### Overview

![Overview](resources/overview_page.png)

---

### Settings

![Settings](resources/settings_page.png)

---

## 🚀 Installation

### Clone Repository

```bash
git clone https://github.com/NidhiMahyavanshi/SpendWise-ExpenseTracker-React-Redux.git
cd SpendWise-ExpenseTracker-React-Redux
```

---

## Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend` folder.

```env
MONGO_URL=your_mongodb_connection_string
PORT=3000
CORS_ORIGIN=http://localhost:5173
JWT_SECRET=your_jwt_secret
REFRESH_SECRET=your_refresh_secret
```

Start Backend

```bash
npm run dev
```

---

## Frontend Setup

```bash
cd spend-wise
npm install
npm run dev
```

Frontend runs on:

```
http://localhost:5173
```

Backend runs on:

```
http://localhost:3000
```

---

## 📦 Scripts

### Backend

```bash
npm run dev
npm start
```

### Frontend

```bash
npm run dev
npm run build
```

---

## 🔐 Environment Variables

Backend requires:

- MONGO_URL
- JWT_SECRET
- REFRESH_SECRET
- PORT
- CORS_ORIGIN

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository.
2. Create your feature branch.
3. Commit your changes.
4. Push the branch.
5. Open a Pull Request.

---

## 🙏 Acknowledgements

This repository is based on an open-source SpendWise Expense Tracker project and has been used for learning and portfolio purposes. Please refer to the original project for the initial implementation.

---

## 👩‍💻 Repository

https://github.com/NidhiMahyavanshi/SpendWise-ExpenseTracker-React-Redux

---

## 📄 License

This project is distributed under the MIT License.
