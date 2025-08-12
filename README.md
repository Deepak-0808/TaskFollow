# 📋 TaskFollow (Project and Task Management System)

TaskFollow is a project and task management web application built using **MongoDB**, **Express**, **ReactJS**, and **NodeJS**.  
It allows users to create, update, and delete projects, manage tasks within those projects, and track progress with an intuitive UI.

---

## 💡 About this Project

TaskFollow is designed to help individuals and teams stay organized by breaking down projects into tasks.  
You can create multiple projects, add tasks to each project, update their status, and remove them when complete.  
This project contains **two main parts**:  
1. **Backend** – API built with Node.js, Express, and MongoDB.  
2. **Frontend** – React-based UI styled with TailwindCSS.

---

## ⚡ Technologies

**Core Stack:**
- `MONGODB`
- `EXPRESS`
- `REACT JS`
- `NODE JS`
- `TAILWINDCSS`

**Dependencies:**
- `AXIOS`
- `REACT ROUTER`
- `REACT TOASTIFY`
- `DOTENV`
- `MONGOOSE`
- `CORS`

---

## 🚦 Running the Project

Follow these steps to run **TaskFollow** locally.

---

### 1️⃣ Prerequisites

- Node.js installed ([Download here](https://nodejs.org/))
- MongoDB Atlas account or a local MongoDB instance
- Git installed

---

### 2️⃣ Clone the Repository

```bash
git clone https://github.com/<your-username>/TaskFollow.git
cd TaskFollow
```

### 3️⃣ Backend Setup
```bash
cd backend
npm install
```

Create .env file in backend folder:
```bash
PORT=5000
MONGO_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/taskfollow
```

Run Backend Server:
```bash
npm start
```

The backend will be available at:
http://localhost:5000

### 4️⃣ Frontend Setup
```bash
cd ../frontend
npm install
```

Create .env file in frontend folder:
```bash
REACT_APP_BASE_URL=http://localhost:5000/api
```

Run Frontend Server:
```bash
npm run dev
```
The frontend will be available at:
http://localhost:5173

### 📦 Seeder Instructions
Seeder scripts help you populate the database with initial test data.

Run Seeder:
```bash
cd backend
node seeders/seed.js
```

## ✨ Features

### 📂 **Project Management**
- **Create, update, and delete** projects  
- View detailed project information  

### ✅ **Task Management**
- Add tasks to a specific project  
- Update task status: `Pending`, `In Progress`, `Completed`  
- Delete tasks easily  

### 🎨 **UI Enhancements**
- **Responsive design** using TailwindCSS  
- **Status-based color coding** for quick identification  


---

## ⚠️ Known Limitations
- ❌ **No authentication system** (all data is publicly accessible)  
- ❌ **No file uploads** for projects/tasks  
- ⚠️ Limited **filtering** and **sorting** options for tasks  
- ❌ No **role-based access control**


## 📸 Screenshots

### Login Page
<img src="https://github.com/user-attachments/assets/f4db87f3-ff70-4b9a-9607-7478be745e86" alt="Dashboard" width="800">

### Register Page
<img width="1919" height="911" alt="image" src="https://github.com/user-attachments/assets/8a5913d1-7052-4609-83d0-dedd09999a58" />


### Dashboard View 
<img width="1919" height="906" alt="image" src="https://github.com/user-attachments/assets/db86177f-499e-4f31-b987-5f63a945ed45" />


### Project Details  
<img width="1919" height="914" alt="image" src="https://github.com/user-attachments/assets/352cc9f7-e1df-40c1-9016-5dbfa9a8fc5c" />

### Add New Task
<img width="1919" height="910" alt="image" src="https://github.com/user-attachments/assets/69f573fe-c3a0-4588-8e53-ba145d4ebf45" />

### Add New Project
<img width="1919" height="912" alt="image" src="https://github.com/user-attachments/assets/e11adc02-d8f1-4427-968f-e3ed94477131" />

## 🚀 Live Demo  
[Click here to view the live app](https://task-follow.vercel.app/)




