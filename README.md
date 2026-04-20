# 🌾 CropNivara – Smart Crop Advisory System

**Department of Higher Education, Government of Punjab**
**Smart India Hackathon 2025 – Agriculture, FoodTech & Rural Development**

---

## 📋 Project Overview

CropNivara is a multilingual, AI-powered smart crop advisory web platform designed to empower small and marginal farmers across India with real-time, location-specific agricultural guidance.

---

## 📁 File Structure

```
cropnivara/
├── index.html                  ← Homepage
├── css/
│   └── style.css               ← Complete stylesheet (responsive)
├── js/
│   └── main.js                 ← JavaScript (forms, validation, UI)
├── pages/
│   ├── advisory.html           ← Crop Advisory Form
│   ├── disease.html            ← Pest & Disease Detection
│   ├── market.html             ← Market Price Tracker
│   ├── weather.html            ← Weather & Agri Alerts
│   ├── register.html           ← Farmer Registration
│   └── contact.html            ← Contact & Support
└── php/
    ├── advisory_handler.php    ← Advisory form backend (PHP)
    ├── register_handler.php    ← Registration backend (PHP)
    └── contact_handler.php     ← Contact form backend (PHP)
```

---

## 🚀 Features

| Feature | Description |
|---|---|
| 🌾 Crop Advisory | Personalized fertilizer, irrigation, pest, harvest advice |
| 🔬 Disease Detection | AI image upload and diagnosis (200+ diseases) |
| 📊 Market Prices | Live mandi rates + MSP comparison |
| 🌦️ Weather Alerts | 7-day forecast + crop-specific agri alerts |
| 📝 Farmer Registration | Full registration with PHP backend & validation |
| 📞 Voice/IVR Support | Toll-free helpline stub (1800-180-1551) |
| 🌐 Multilingual | 12+ Indian languages supported |
| 📱 Responsive | Mobile-first, works on all screen sizes |

---

## 🛠️ Setup Instructions

### Option A: Static (No PHP) — Open directly in browser
- Open `index.html` in any modern browser
- All JS features work without a server

### Option B: With PHP Backend
1. Install XAMPP / WAMP / LAMP
2. Copy `cropnivara/` folder to `htdocs/` (XAMPP) or `www/` (WAMP)
3. Start Apache server
4. Open `http://localhost/cropnivara/`
5. Forms will POST to `php/` handlers

### Option C: Deploy to shared hosting
1. Upload all files via FTP
2. PHP 7.4+ required
3. Enable `mod_rewrite` for clean URLs

---

## 💻 Technologies Used

- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **Backend:** PHP 8.x
- **Fonts:** Playfair Display, DM Sans, Space Mono (Google Fonts)
- **Design:** CSS Custom Properties, CSS Grid/Flexbox, CSS Animations
- **No frameworks or external JS libraries required**

---

## 🔌 Production Integrations (Stubs Included)

| Service | Purpose | Provider |
|---|---|---|
| SMS API | Advisory & OTP SMS | MSG91 / Twilio |
| IVR Call | Voice advisory delivery | Exotel / MCUBE |
| Weather API | Real-time weather data | IMD / OpenWeatherMap |
| Disease AI | CNN model inference | TensorFlow Serving |
| Market Data | Live mandi prices | Agmarknet / eNAM API |
| Database | Farmer records | MySQL / PostgreSQL |

---

## 📞 Support

- **Helpline:** 1800-180-1551 (Toll Free)
- **Email:** support@cropnivara.gov.in
- **Department:** Higher Education, Govt. of Punjab, Chandigarh – 160001

---

© 2025 CropNivara | Department of Higher Education, Government of Punjab
