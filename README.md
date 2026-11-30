# 📚 Bookstore

A full-stack online bookstore where users can browse books, add them to a cart, save favorites, and make purchases. The website is containerized with Docker.

<img width="1366" height="643" alt="image" src="https://github.com/user-attachments/assets/a91b7311-1204-4658-9adf-29c53fd35682" />


---

## 📑 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Screenshots](#-screenshots)
- [Author](#-author)

---

## ✨ Features

- 📖 **Browse books** in the store
- 🛒 **Shopping cart**: add books and purchase them
- ❤️ **Favorites**: save books you like
- 🔌 **REST API** backend for managing books (controller, model and routes)
- 🐳 **Dockerized** frontend and backend for consistent setup anywhere
- 🚀 **Automated deployment** with a Jenkins CI/CD pipeline

---

## 🛠 Tech Stack

**Frontend**
- React (built with Vite)
- Tailwind CSS
- Redux for state management
- Firebase
- ESLint

**Backend**
- Node.js
- Express
- MongoDB

**DevOps**
- Docker and Docker Compose
- Jenkins
- Docker Hub

---

## 📁 Project Structure

```
Bookstore/
├── backend/
│   ├── src/
│   │   └── books/
│   │       ├── book.controller.js
│   │       ├── book.model.js
│   │       └── book.route.js
│   ├── index.js
│   ├── dockerfile
│   └── package.json
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── context/
│   │   ├── firebase/
│   │   ├── pages/
│   │   ├── redux/
│   │   ├── routers/
│   │   ├── utils/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── dockerfile
│   ├── index.html
│   ├── tailwind.config.js
│   ├── vite.config.js
│   └── package.json
├── docker-compose.yml
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- [Git](https://git-scm.com/)
- [Docker](https://www.docker.com/) and Docker Compose

### Run with Docker

```bash
# 1. Clone the repository
git clone https://github.com/Ta-Batool/Bookstore.git
cd Bookstore

# 2. Build and start the frontend and backend containers
docker-compose up --build
```

To stop everything:

```bash
docker-compose down
```

### Environment Variables

The backend reads its configuration from a `.env` file inside the `backend/` folder (for example, your MongoDB connection details). Create this file before running the app. Never commit real secrets to GitHub.

---

## ⚙️ CI/CD Pipeline

This project uses **Jenkins** to automatically build and deploy the app whenever code is pushed to the `main` branch. Manual triggers are also enabled for deployment.

**Pipeline stages:**

1. **Checkout**: fetches the latest code from the `main` branch
2. **Docker Login**: logs into Docker Hub using credentials stored securely in Jenkins
3. **Build and Push Images**: builds and pushes Docker images using Docker Compose
4. **Run Containers**: deploys the containers with Docker Compose in detached mode

### Dockerization

Both the frontend and the backend have their own Dockerfile, and `docker-compose.yml` lets the two containers communicate with each other.

---

## 🖼 Screenshots

<img width="1366" height="640" alt="image" src="https://github.com/user-attachments/assets/cb664fb8-d69b-44ed-86db-7d7db6707bf2" />
<img width="683" height="480" alt="image" src="https://github.com/user-attachments/assets/58cfb6cb-57cc-4a5f-ae94-928ed7692b57" />


---

## 👤 Author

- GitHub: [@Ta-Batool](https://github.com/Ta-Batool)

---

⭐ If you found this project useful, consider giving it a star!
