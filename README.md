# 🌿 Rosie Wellness Spa — Online Booking Portal

[![Live Booking Site](https://img.shields.io/badge/Live%20Booking-hvslot.github.io-2E7D32?style=for-the-badge&logo=githubpages&logoColor=white)](https://hvslot.github.io/rosie-wellness-spa-booking/)
[![Languages](https://img.shields.io/badge/Languages-EN%20%7C%20VI%20%7C%20KO%20%7C%20JA%20%7C%20ZH-D4A017?style=for-the-badge)](#multilingual-architecture)
[![Backend](https://img.shields.io/badge/Backend-Google%20Sheets%20%2B%20Apps%20Script-0F9D58?style=for-the-badge&logo=googlesheets&logoColor=white)](#google-sheets--apps-script-setup)
[![Deposit Policy](https://img.shields.io/badge/Deposit-No%20Credit%20Card%20Required-3E2723?style=for-the-badge)](#key-features)

**Rosie Wellness Spa** is a private, boutique wellness sanctuary located at **01 An Thuong 4 Street in Da Nang**, steps from **My Khe Beach**[cite: 6, 13, 18]. Designed for travelers, couples, expats, and remote professionals seeking unhurried recovery, the spa pairs traditional Asian healing arts—including volcanic hot stone therapy, synchronized four-hands massage, oil-free Thai stretching, and warm coconut oil scalp rituals—with botanical facials, natural body scrubs, and complete beauty care in quiet, four-wall private rooms[cite: 6, 13, 16, 18]. Open daily from **9:00 AM to 2:00 AM**, Rosie Wellness Spa offers transparent Vietnamese Dong (VND) pricing with tips included, multilingual support, and seamless online booking with no credit card or deposit required for groups under five[cite: 6, 13, 16].

🔗 **Live Booking Portal:** [https://hvslot.github.io/rosie-wellness-spa-booking/](https://hvslot.github.io/rosie-wellness-spa-booking/)

---

## ✨ Key Features

* **Complete 27-Service Catalog (`SRV-01` – `SRV-27`):** Covers every signature spa package, full-body therapy, targeted focus treatment, and scalp/beauty ritual so zero services are missed.
* **Multi-Service & Multi-Quantity Cart:** Guests and group organizers can add multiple distinct services into a single reservation (e.g., `2× Rosie Premium Package (180')` + `1× Foot Massage with Hot Stone (60')`), adjust guest quantities per treatment, and view real-time total guests, session duration, and VND pricing.
* **Academic Multilingual Interface (English Primary + Vietnamese #1):** Defaults to **English (`en`)** on load, featuring **Tiếng Việt (`vi`)** with formal wellness terminology at the top of the translated language selector alongside **한국어 (`ko`)**, **日本語 (`ja`)**, and **中文 (`zh`)**.
* **Enhanced Booking Form with Special Requests:** Captures Full Name, Email, Phone/WhatsApp/Zalo, Arrival Date & Time (**Vietnam Time / GMT+7**), Therapist Preference, and a dedicated **Special Requests** field (pressure level, private couple room, sensitive skin/allergies, pregnancy, or focus areas).
* **Zero-Friction Reservation & Instant WhatsApp Concierge:** No login, credit card, or deposit required for groups under 5 guests, plus a one-click WhatsApp summary button upon booking.
* **Automated Google Sheets Sync:** Saves incoming reservations directly into a **`Bookings`** tab and maintains a synchronized **`Services Menu`** catalog tab via Google Apps Script.

---

## 💆 Service Menu Overview (VND / Guest)

| Category | Service IDs | Treatments & Durations | Price Range (VND) |
| :--- | :--- | :--- | :--- |
| **Spa Packages** | `SRV-01` – `SRV-03` | Rosie Premium Package (`180'`), Pampering Package Option 1 (`150'`), Pampering Package Option 2 (`150'`) | `990,000 – 1,250,000 ₫` |
| **Body Therapy** | `SRV-04` – `SRV-14` | Hot Stone Massage (`60'/90'/120'`), Aroma Massage (`60'/90'/120'`), Oil-Free Thai Massage (`60'/90'`), Four Hands Therapy (`60'/90'/120'`) | `470,000 – 1,590,000 ₫` |
| **Focus & Add-Ons** | `SRV-15` – `SRV-23` | Foot Massage with Hot Stone (`60'/90'`), Back & Shoulder Massage (`60'/90'`), Cupping Therapy (`60'/90'/120'`), Ear Cleaning (`30'`), Ear Cleaning, Shaving & Shampoo (`45'`) | `150,000 – 850,000 ₫` |
| **Beauty & Scalp** | `SRV-24` – `SRV-27` | Shampoo Package (`45'`), Head-Face Spa (`75'`), Facial Care (`60'`), Natural Body Scrub (`60'`) | `300,000 – 490,000 ₫` |

---

## 🌐 Multilingual Architecture

1. **Canonical English Source (`en`):** All service IDs (`SRV-01` to `SRV-27`), durations, VND rates, and Google Sheets payload keys remain anchored in English so front-desk staff and automated emails receive uniform data.
2. **Academic Vietnamese Priority (`vi`):** Positioned first in the language switcher dropdown (`<option value="vi">`) using clinical wellness terminology (e.g., *Tẩy tế bào chết da đầu*, *Liệu pháp bấm huyệt phản xạ*, *Trị liệu bốn tay đồng điệu*).
3. **East Asian Traveler Localization (`ko`, `ja`, `zh`):** Full UI labels, category filters, service descriptions, and form placeholders dynamically update `document.documentElement.lang` when switched.

---

## 📊 Google Sheets & Apps Script Setup

### Step 1: Create the Google Spreadsheet
Create a new Google Sheet named **`Rosie Wellness Spa - GitHub Booking Database`** with two tabs (using clean space-separated headers):

1. **`Bookings` Tab (`A1:M1`):**
   ```text
   Booking ID | Created At | Guest Name | Email | Phone WhatsApp | Arrival Date | Arrival Time | Total Guests | Duration Mins | Total Price VND | Selected Services | Therapist Preference | Special Requests
