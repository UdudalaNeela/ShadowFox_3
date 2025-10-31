
# 🧾 Client Management Portal

![HTML5](https://img.shields.io/badge/Frontend-HTML5-orange?style=flat-square)
![CSS3](https://img.shields.io/badge/Style-CSS3-blue?style=flat-square)
![JavaScript](https://img.shields.io/badge/Logic-JavaScript-yellow?style=flat-square)
![Node.js](https://img.shields.io/badge/Backend-Node.js-brightgreen?style=flat-square)
![Express](https://img.shields.io/badge/API-Express-lightgrey?style=flat-square)
![MongoDB](https://img.shields.io/badge/Database-MongoDB-green?style=flat-square)
![Render](https://img.shields.io/badge/Deployed%20on-Render-purple?style=flat-square)
![GitHub Pages](https://img.shields.io/badge/Frontend-GitHub%20Pages-blueviolet?style=flat-square)

## 🌐 Live Demo

- 🔹 **Frontend:** [https://ududalaneela.github.io/ShadowFox_3/](https://ududalaneela.github.io/ShadowFox_3/)
- 🔹 **Backend API:** [https://shadowfox-3.onrender.com](https://shadowfox-3.onrender.com)

## 🧩 Project Overview

The **Client Management Portal** is a simple, modern full-stack web application that allows users to add, view, and manage client details with a clean and responsive interface.  
Built using **HTML, CSS, JS (frontend)** and **Node.js, Express, MongoDB (backend)** — deployed via **GitHub Pages** and **Render**.


## ✨ Features

✅ Add new client (Name & Email)  
✅ View saved client list instantly  
✅ Delete existing clients  
✅ Real-time success/error messages  
✅ Fully responsive and accessible UI  
✅ Secure backend connection using REST API  

## 📁 Folder Structure


ShadowFox_3/
│
├── index.html         # Frontend UI
├── style.css          # Styling for modern UX
├── script.js          # Handles form and API logic
│
├── server.js          # Node.js backend server
├── package.json       # Dependencies and scripts
├── package-lock.json  # Dependency lock file
├── .env.example       # Example for environment variables
└── README.md          # Project documentation

---

## ⚙️ Local Setup

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/UdudalaNeela/ShadowFox_3.git
cd ShadowFox_3
````

### 2️⃣ Install Dependencies

```bash
npm install
```

### 3️⃣ Create `.env` File

```env
MONGO_URI=your_mongodb_connection_string
PORT=5000
```

### 4️⃣ Start the Backend

```bash
npm start
```

Server runs at ➜ [http://localhost:5000](http://localhost:5000)

### 5️⃣ Open the Frontend

Open `index.html` in your browser (or run using VS Code Live Server).

---

## 🌍 Deployment Setup

### 🖥️ Frontend (GitHub Pages)

1. Push frontend files to GitHub.
2. Go to **Settings → Pages → Deploy from branch → main/root**.
3. Live link:
   ➜ [https://ududalaneela.github.io/ShadowFox_3/](https://ududalaneela.github.io/ShadowFox_3/)

### ⚙️ Backend (Render)

1. Visit [https://render.com](https://render.com) → **New Web Service**
2. Connect GitHub repository
3. Add environment variables:

   ```
   MONGO_URI = your_mongodb_connection_string
   PORT = 10000
   ```
4. Set **Start Command:**

   ```bash
   npm start
   ```
5. After deployment, you’ll get:
   ➜ [https://shadowfox-3.onrender.com](https://shadowfox-3.onrender.com)

---

## 🔗 Connect Frontend & Backend

In your `script.js`, replace:

```js
const BACKEND_BASE = "https://shadowfox-3.onrender.com";
```

Then redeploy your GitHub Pages frontend.
Now both parts are connected 🎯

---

## 🧰 API Endpoints

| Method | Endpoint     | Description           |
| ------ | ------------ | --------------------- |
| GET    | `/`          | Welcome test route    |
| POST   | `/add-user`  | Add a new client      |
| GET    | `/users`     | Fetch all clients     |
| DELETE | `/users/:id` | Delete a client by ID |

**Sample Request:**

```json
{
  "name": "John Doe",
  "email": "john@example.com"
}
```

**Sample Response:**

```json
{
  "message": "✅ User saved successfully!"
}
```

---

## 🎨 UX Design Highlights

* 🧾 **Simple Input Form:** Name & Email fields
* 🎨 **Clean UI:** Soft shadows, rounded borders
* 💬 **Feedback:** Animated success/error messages
* 📱 **Responsive Design:** Works on all devices
* ⚡ **Microinteractions:** Button hover and focus states

---

## 🎨 Color Palette

| Purpose    | Color     |
| ---------- | --------- |
| Primary    | `#ff1744` |
| Background | `#f5f5f5` |
| Success    | `#4CAF50` |
| Error      | `#f44336` |

---

## 🧠 Tech Stack

| Layer     | Technology                                |
| --------- | ----------------------------------------- |
| Frontend  | HTML5, CSS3, JavaScript                   |
| Backend   | Node.js, Express.js                       |
| Database  | MongoDB (Mongoose)                        |
| Hosting   | GitHub Pages (Frontend), Render (Backend) |
| Utilities | dotenv, cors                              |

---

## 🖼️ UI Preview

```
+------------------------------------------------+
|         Client Management Portal               |
|------------------------------------------------|
| [ Name: John Doe ]                             |
| [ Email: john@example.com ]                    |
| [ Save ] [ Reset ]                             |
| ✅ Client saved successfully!                  |
|------------------------------------------------|
| Clients List:                                  |
| John Doe — john@example.com   [ Delete ]       |
+------------------------------------------------+
```

---

## 👨‍💻 Author

**Developed by:** Ududala Neela
**Program:** ShadowFox Internship
**Frontend:** [https://ududalaneela.github.io/ShadowFox_3/](https://ududalaneela.github.io/ShadowFox_3/)
**Backend:** [https://shadowfox-3.onrender.com](https://shadowfox-3.onrender.com)
**GitHub:** [https://github.com/UdudalaNeela](https://github.com/UdudalaNeela)

---

## 🏁 License

This project is open-source and available under the **MIT License**.

---

### 💬 Feedback

If you like this project or have suggestions for improvements,
⭐ **Star this repository** or open an issue on GitHub!

