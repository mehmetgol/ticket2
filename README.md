# Ticket Management System (Milestone 1 Prototype)

## Project Overview
This project is a web-based Ticket Management System developed using React (Vite) and Supabase. The main objective of the system is to provide a role-based platform where users can log in securely and access different dashboards depending on their assigned role. The target audience includes administrators who manage the system, suppliers/staff who handle ticket operations, and students/users who submit and track support requests. This repository represents the Milestone 1 prototype version, focusing on technical functionality rather than final UI design.

---

## API
The application integrates with a third-party map API to display event locations.

Example integrations:

Google Maps API / Mapbox / Leaflet

## 🧠 Business Logic

Key business logic implemented:

Ticket availability validation
Preventing overbooking
Multi-step ticket reservation workflow
Ticket code generation and uniqueness

## 🔔 Notification System

Notifications are sent when:

a ticket is reserved
an event is cancelled
an organizer updates an event

Supported types:

in-app notifications
optional email notifications

## Features (Milestone 1 Requirements)
- Authentication System (Login / Logout)
- Role-Based Access Control (RBAC) with 3 distinct roles:
    - Admin
    - Supplier (Staff role)
    - Student (User role)
- Role-Based Dashboard Redirection
- Protected Routes (Unauthorized access is blocked)
- Supabase Integration (Cloud backend connection)
    - Fetch user profile and role from database
    - Store and manage user-related data
- Global State Management using Zustand

---

## Technologies Used
- React (Vite)
- JavaScript
- Supabase (Authentication + Database)
- Zustand (State Management)
- React Router DOM

---

## User Roles & Redirect Pages
| Role     | Redirect Page |
|----------|--------------|
| Admin    | `/admin-panel` |
| Supplier | `/supplier-panel` |
| Student  | `/student-panel` |

---

## Installation & Setup

git clone <REPO_URL>
cd ticket
npm install

VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
npm run dev
http://localhost:5173


## 👥 Team Members and Responsibilities
- Ozan Erdem Tunçer → Both side mostly Backend development
- Mehmet Emre Göl  → Both side mostly Frontend development
- Hacı Emir Yılmaz  → Both side mostly Database management
- Arda Aslanbaba   → Both side mostly Frontend /Testing


## 🚀 Installation
1. Clone the repository
2. Run `npm install`
3. Run `npm run dev`


## 📜 License

This project is developed for educational purposes.

## 🔗 GitHub Link
https://github.com/ozanerdem58/Campus-Ticket