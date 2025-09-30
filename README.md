# Jobify: MERN Stack Job Portal 🚀

A comprehensive job portal application built with the **MERN** (MongoDB, Express.js, React.js, Node.js) stack. Jobify allows users to seamlessly browse job listings, submit applications, and manage their professional journey.



---

## Features

-   **Secure User Authentication:** JWT-based authentication for both job seekers and employers, with password hashing using Bcrypt.
-   **Dynamic Job Listings:** Browse, search, and filter a wide range of job listings fetched from a MongoDB database.
-   **Full Application Management:** Job seekers can track their applications, while employers can efficiently manage incoming candidate submissions.
-   **Cloud Image Uploads:** User avatars and company logos are handled seamlessly using Cloudinary.
-   **Responsive Design:** A clean user interface built with Bootstrap ensures a great experience on all devices.

---

## Technologies Used 💻

-   **Frontend:** React.js, React Router, Bootstrap
-   **Backend:** Node.js, Express.js, MongoDB
-   **Authentication:** JSON Web Tokens (JWT), Bcrypt
-   **Image Storage:** Cloudinary
-   **Deployment:** Vercel (Frontend), Render (Backend), MongoDB Atlas (Database)

---

## Getting Started

Follow these steps to get a local copy of the project up and running.

### Prerequisites

-   Node.js (v22.2.0 or higher)
-   MongoDB Atlas account
-   Cloudinary account

### Installation

1.  **Clone the repository:**
    ```sh
    git clone [https://github.com/YashG504/Jobify.git](https://github.com/YashG504/Jobify.git)
    ```
2.  **Navigate to the project directory:**
    ```sh
    cd Jobify
    ```
3.  **Install backend dependencies:**
    ```sh
    cd backend
    npm install
    ```
4.  **Install frontend dependencies:**
    ```sh
    cd ../frontend
    npm install
    ```
5.  **Set up environment variables:**
    In the `/backend` directory, create a `config` folder. Inside it, create a file named `config.env` and add the following variables with your credentials:
    ```env
    PORT=4000
    CLOUDINARY_API_KEY=your_api_key
    CLOUDINARY_API_SECRET=your_api_secret
    CLOUDINARY_CLOUD_NAME=your_cloud_name
    FRONTEND_URL=http://localhost:5173
    DB_URL=your_mongodb_atlas_url
    JWT_SECRET_KEY=your_super_secret_key
    JWT_EXPIRE=7d
    COOKIE_EXPIRE=7
    ```
6.  **Run the backend server:**
    (Make sure you are in the `/backend` directory)
    ```sh
    node server.js
    ```
7.  **Run the frontend application:**
    (Make sure you are in the `/frontend` directory)
    ```sh
    npm run dev
    ```
You can now view the app in your browser at `http://localhost:5173`.

---

## Contributing

Contributions make the open-source community an amazing place to learn and create. Any contributions you make are **greatly appreciated**.

1.  Fork the Project
2.  Create your Feature Branch (`git checkout -b feature/NewFeature`)
3.  Commit your Changes (`git commit -m 'Add some NewFeature'`)
4.  Push to the Branch (`git push origin feature/NewFeature`)
5.  Open a Pull Request

---

## Contact

**YASH GHOTEKAR** - [GitHub](https://github.com/YashG504)

Project Link: [https://github.com/YashG504/Jobify.git](https://github.com/YashG504/Jobify.git)