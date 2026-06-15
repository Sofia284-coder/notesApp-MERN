# 📝 MERN Stack Note Taking App ✨

This repository contains a full-stack Note-Taking application built as a guided learning project. I developed this by following a detailed tutorial to transition from theoretical knowledge to practical implementation of the MERN stack.

The focus of this project was not just on building a CRUD app, but on understanding **professional-grade concepts** and modern industry standards for web applications.

---

## 🎓 What I Learned

By following this tutorial, I gained hands-on experience with several advanced concepts that are essential for real-world development:

### 1. The MERN Ecosystem
Successfully integrated all four components of the stack: **MongoDB** (Database), **Express** (Backend Framework), **React** (Frontend Library), and **Node.js** (Runtime Environment).

### 2. Modern API Communication
* **Axios:** Learned how to use Axios to handle asynchronous HTTP requests, manage headers, and handle responses/errors gracefully on the frontend.
* **REST API Design:** Built and tested routes for GET, POST, PUT, and DELETE methods using proper status codes.

### 3. Database & Traffic Management
* **MongoDB Atlas:** Set up a cloud database, configured network access, and handled connection strings.
* **Rate Limiting with Upstash:** Implemented a real-world security layer using Redis to prevent API abuse and manage traffic.

### 4. Professional Architecture
* **File Structure:** Learned how to organize code into a scalable architecture using dedicated folders for `models`, `routes`, and `controllers`.
* **Environment Security:** Used `.env` files to keep sensitive information like database URIs and API tokens secure.

---

## ⚙️ Project Setup

### 🏗️ Backend Setup
1. Navigate to the backend directory:
   ```bash
   cd backend

```

2. Install dependencies:
```bash
npm install

```


3. Create a `.env` file in the `/backend` folder and add your credentials:
```env
MONGO_URI=<your_mongo_uri>
UPSTASH_REDIS_REST_URL=<your_redis_rest_url>
UPSTASH_REDIS_REST_TOKEN=<your_redis_rest_token>
NODE_ENV=development

```


4. Start the development server:
```bash
npm run dev

```



### 💻 Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend

```


2. Install dependencies:
```bash
npm install

```


3. Start the React application:
```bash
npm run dev

```



---

## 🚀 Features

* **Full CRUD:** Create, Read, Update, and Delete notes.
* **Responsive UI:** Optimized for both desktop and mobile views.
* **Security:** Integrated rate limiting to protect the API.
* **Clean Code:** Follows a modular directory structure for better maintainability.

---

## 📜 Acknowledgments

This project was built following a comprehensive tutorial to master the fundamentals of the MERN stack.

* **Tutorial Reference:** This project is a direct implementation of a tutorial designed to teach full-stack development.
* **Purpose:** Built for educational purposes to understand how individual technologies in the MERN stack communicate and to explore new concepts like Upstash Redis and Axios integration.
* **Credits:** All credit for the original project logic and design goes to the tutorial creator.

```
https://youtu.be/F9gB5b4jgOI?si=SfUsDz98UI2HBI5_
https://github.com/burakorkmez/mern-thinkboard
```
