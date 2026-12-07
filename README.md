# KODINC Official Web Storefront

A modern, responsive web storefront and digital product catalog built for **KODINC** (*"Feed Your Mood"*), a student-run food and beverage venture. The platform showcases the brand profile, presents an interactive menu of homemade snacks and beverages, and streamlines customer orders through an integrated shopping cart and direct WhatsApp checkout.

**Live Website:** [kodinc.vercel.app](https://kodinc.vercel.app)

---

## Project Overview

KODINC Official Web Storefront was created to establish a professional digital presence and simplify the pre-order and direct-ordering workflow for customers. Rather than relying solely on manual chat inquiries, customers can browse available food and drink variants, inspect pricing, build their order in a dynamic cart, and send a formatted order summary directly via WhatsApp.

### Academic Context

This project was developed as part of the business and technology deliverable for the **Entrepreneurship (Kewirausahaan)** course in **Semester 5**, Bachelor of Computer Science (S1 Ilmu Komputer) program at **Universitas Negeri Jakarta (UNJ)**. The web application is fully completed, deployed, and actively supports brand operations alongside social media channels (`@thekodinc`).

---

## Key Features

* **Brand Profile and Identity:** Introduces the KODINC story, culinary concept, and brand values in a clean, engaging landing experience.
* **Categorized Interactive Menu:** Displays product listings with clear pricing and variant details across four main categories.
  * **Donuts:** Chocolate, Strawberry, Cheese, Milk Powder, and Half Cheese Half Chocolate.
  * **Cookies:** Original and Red Velvet.
  * **Dimsum:** Original, Mentai Original, Mentai Cheese, and Goreng Keju.
  * **Beverages:** Choco Dreamy and Coffee Creamy.
* **Shopping Cart Management:** Allows customers to add multiple items, adjust quantities dynamically, and review real-time subtotal calculations.
* **Direct WhatsApp Checkout:** Automatically formats the customer's cart items and order details into a ready-to-send WhatsApp message for fast confirmation and direct delivery coordination.
* **FAQ and Contact Section:** Provides quick answers to common ordering and delivery questions alongside direct contact and social media links.
* **Responsive Mobile-First Design:** Optimized for smooth navigation and quick ordering across mobile phones, tablets, and desktop browsers.

---

## Technology Stack

* **Frontend Library:** React.js
* **Build Tool:** Vite
* **Styling:** Tailwind CSS
* **Deployment and Hosting:** Vercel

---

## Project Architecture

The codebase follows a modular component-based architecture to separate product data, UI sections, and interactive cart state management.

```text
Kodinc-Web/
├── public/                 # Static brand icons and public assets
├── src/
│   ├── assets/             # Product photography and brand graphics
│   ├── components/         # Reusable UI sections (Navbar, Hero, Menu, Cart, FAQ, Footer)
│   ├── data/               # Structured menu catalog and pricing data
│   ├── App.jsx             # Main layout and cart state orchestration
│   └── main.jsx            # Application entry point
├── index.html              # Root HTML document and metadata
├── package.json            # Project dependencies and build scripts
└── vite.config.js          # Vite bundler configuration
```

---

## Contributors

### Web Developer
* **Kemal Dermawan** (Sole designer and frontend developer responsible for building, styling, and deploying the web storefront)

### KODINC Entrepreneurship Group (Semester 5)
* Kemal Dermawan
* Dayu Aji Priawan
* Rafiandra Dirga Meazza
* Andra Aldovian Syarief

---

## Usage and Copyright

All rights reserved. This repository is made public strictly for portfolio showcase and academic evaluation purposes. The source code, visual assets, product photography, and brand identity belong exclusively to **KODINC** and may not be copied, redistributed, or used for commercial purposes without prior permission.
