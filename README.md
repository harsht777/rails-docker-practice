# 🚀 Dockerized Ruby on Rails Application

This project demonstrates how to containerize a Ruby on Rails application using Docker.
The application runs inside a Docker container and is accessible on `localhost:3000`.

---

## 🧰 Prerequisites

Make sure you have the following installed:

* Docker
* Git
* WSL / Linux / macOS

---

## 📥 Clone the Repository

```bash
git clone https://github.com/harsht777/rails-docker-practice.git
cd rails-docker-practice
```

---

## 🐳 Build Docker Image

```bash
docker build -t rails-realworld .
```

---

## ▶️ Run Docker Container

```bash
docker run -p 3000:3000 rails-realworld
```

---

## 🔍 Check Running Containers

```bash
docker ps
```

---

## 🛠 Run Database Migrations

Open a new terminal and run:

```bash
docker exec -it <container_id> bash
```

Then inside the container:

```bash
rails db:migrate
```

---

## 🌐 Access the Application

Open your browser:

```
http://localhost:3000
```

---

## 🛑 Stop the Container

```bash
docker stop <container_id>
```

---

## 🧹 Remove the Container (Optional)

```bash
docker rm <container_id>
```

---

## 📁 Project Structure

```
.
├── Dockerfile
├── Gemfile
├── Gemfile.lock
├── app/
├── config/
├── db/
├── lib/
├── public/
└── README.md
```

---

## ⚠️ Common Issues & Fixes

### ❌ Ruby Version Mismatch

**Error:**

```
Your Ruby version is X, but Gemfile specifies Y
```

**Fix:**
Update Dockerfile to match Ruby version in Gemfile.

---

### ❌ Pending Migration Error

**Error:**

```
ActiveRecord::PendingMigrationError
```

**Fix:**

```
rails db:migrate
```

---

## 🧠 What I Learned

* Writing Dockerfile for Rails apps
* Building Docker images
* Running containers
* Debugging container errors
* Running database migrations inside containers
* Using Git with Docker projects

---

## 🛠 Tech Stack

* Ruby on Rails
* Docker
* Git & GitHub
* WSL (Ubuntu)

---

## 👨‍💻 Author

**Harshit Saharan**

---

## ⭐ Acknowledgment

This project is based on an open-source Rails application and is used for learning Docker and DevOps fundamentals.

---

## 🚀 Future Improvements

* Add Docker Compose (Rails + PostgreSQL)
* Deploy on AWS EC2
* Add CI/CD pipeline (GitHub Actions)
