# 🚗 Car Rental Website

A modern, responsive **car rental web application** built using **Next.js (App Router)** and **React**. This project demonstrates a clean frontend architecture for a car rental platform, including browsing cars, managing favourites, filling booking forms, and confirming reservations.

---

## ✨ Short Description

This project is a **frontend-focused car rental website** showcasing real-world UI flows such as selecting cars, submitting booking details, viewing confirmation pages, and navigating static informational pages.

---

## 🛠️ Tech Stack

* **Next.js 13+** (App Router)
* **React**
* **TypeScript**
* **CSS / Global styles**
* **Modern component-based architecture**

---

## 📁 Project Structure

```
car-rent-main/
│
├── app/                    # Next.js App Router
│   ├── page.tsx            # Home page
│   ├── layout.tsx          # Root layout
│   ├── globals.css         # Global styles
│   ├── contact/            # Contact page
│   ├── favourites/         # Favourite cars page
│   ├── form/               # Booking form page
│   └── confirmation/       # Booking confirmation page
│
├── components/             # Reusable UI components
│   ├── ClientUserButton.tsx
│   ├── ConfirmationPage.tsx
│   ├── Form.tsx
│   ├── Hero.tsx
│   ├── Navbar.tsx
│   └── ...
│
├── public/                 # Static assets (images, icons)
│
├── .env.local              # Environment variables
├── .gitignore
└── README.md
```

---

## 🚀 Features

* 🏠 Home page with hero section
* 🚘 Browse available cars
* ❤️ Add cars to favourites
* 📝 Booking form with user details
* ✅ Booking confirmation screen
* 📞 Contact page
* 📱 Fully responsive layout

---

## 🌍 Live Deployment

The project is deployed and publicly accessible on **Netlify**:

🔗 **Live Demo:** [https://driftly.netlify.app](https://driftly.netlify.app)

---

## ▶️ Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Run the development server

```bash
npm run dev
```

### 3. Open in browser

```
http://localhost:3000
```

---

## 🎯 Project Scope

* This project is **frontend-only** by design
* No backend or database integration
* API calls can be easily added later
* Authentication is currently mocked / UI-only

---

## 🧩 Future Improvements

* Backend integration (Bookings, Users)
* Authentication (NextAuth / Clerk)
* Real-time car availability
* Admin dashboard
* Payment gateway integration

---

## 📌 Ideal Use Cases

* Frontend portfolio project
* UI/UX practice for real-world apps
* Base template for a SaaS rental platform
* College or capstone project

---

## 📄 License

This project is for **educational and portfolio use**. Feel free to modify and extend it.

---

### 👨‍💻 Author

Built with ❤️ as a learning-focused frontend project.