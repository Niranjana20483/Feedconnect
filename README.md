# FeedConnect

A full-stack surplus food redistribution web application connecting **Donors**, **NGOs**, and **Volunteers** in real time to reduce food waste.

## Tech Stack
- **Backend:** Java 17, Spring Boot, Spring Security, JWT, Hibernate/JPA, Maven
- **Frontend:** React (Vite), Leaflet (OpenStreetMap + Nominatim geocoding)
- **Database:** MySQL 8.0 (`feedconnect_db`)

## Features
- **Secure Authentication:** Role-based accounts (**DONOR**, **NGO**, **VOLUNTEER**) with **BCrypt** password hashing and stateless **JWT** authentication
- **Live Dashboard:** Real-time statistics (Total Donations, Servings Saved, Available Now, Delivered)
- **Donation Management:** Post, search, filter (`ALL`, `AVAILABLE`, `CLAIMED`, `DELIVERED`), claim, mark delivered, and delete food donations
- **Interactive Live Pickup Map:** Automatic geocoding via OpenStreetMap Nominatim with click-to-focus markers
- **Modern UI:** High-contrast Matte Black & Golden Yellow theme with a hero banner, dynamic food thumbnails, and a password visibility toggle on login/register

## Project Structure
```text
├── feedconnect/    # Spring Boot backend (Port 8080)
└── frontend/       # React + Vite frontend (Port 5173)
