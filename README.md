<h1 align="center">CampUs - Frontend 🏠</h1>

<p align="center">
  A modern web platform designed to streamline student housing search and rental.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white" alt="Axios" />
</p>

---

## 🎯 The Project

Finding reliable and affordable student housing is a major pain point for university students. **CampUs** was developed to bridge this gap, offering a centralized platform where landlords can advertise rental properties directly to the academic community.

This repository contains the **Frontend application** of the ecosystem.


## 🧠 Engineering Decisions

*   **Decoupled Architecture:** Built as a standalone Next.js client that consumes a separate backend API, allowing for better scalability and separation of concerns.
*   **API Integration:** Used **Axios** to handle asynchronous HTTP requests cleanly, managing states and handling backend responses effectively.
*   **Styling Strategy:** Implemented **Tailwind CSS** to build responsive, utility-first custom layouts based on wireframes, ensuring consistency across mobile and desktop views.

## 🚀 Getting Started

Follow these steps to run the frontend locally. 

### Prerequisites
*   [Node.js](https://nodejs.org/) (v18 or later)
*   npm

### 1. Start the Backend API
This frontend depends on the CampUs backend API to fetch properties and user data. You must clone and start it first:
👉 **[CampUs Backend Repository](https://github.com/PedroWiggersDev/CampusBackend)**

### 2. Setup the Frontend
Once the backend is running, clone this repository:
```bash
git clone [https://github.com/Saigo0/Campus.git](https://github.com/Saigo0/Campus.git)
cd Campus
```

### 3. Install Dependencies
```bash
npm install
```

### 4. Run the Development Server
```bash
npm run dev
```
The application will be available at: `http://localhost:3000`

---

## 🤝 Team & Contributors

Building this platform was a collaborative effort. 

*   **[José Otávio (Saigo0)](https://github.com/Saigo0)** - Frontend Development & Architecture
*   **[Ana Clara (claraacv)](https://github.com/claraacv)** - Frontend Development & UI/UX
*   **[Pedro Wiggers (PedroWiggersDev)](https://github.com/PedroWiggersDev)** - Backend API Architecture
