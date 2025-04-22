# Technical Design Document (TDD)

---

## 1. Overview
The **Community Sustainability Platform** is a full-stack web application designed to engage users in tracking and improving their sustainable practices through utility logging, reward systems, and community leaderboards.

It uses a **React.js** frontend and **Django REST Framework** backend, with data persisted in an **SQLite** (development) or **PostgreSQL** (production) database. The platform supports modular UI components, real-time analytics, and secure RESTful API interactions.

---

## 2. Architecture

![ChatGPT Image Apr 22, 2025, 12_23_58 AM](https://github.com/user-attachments/assets/b9241d9f-8060-49c8-9ddb-9fcfc2b3d238)

---

## 3. Frontend (React.js)

The frontend is located in the `frontend/` directory and uses React.js with modular components. It also includes CSS styling and Context API for theme toggling.

### Core Components:
- **Navbar.js** – Navigation bar with theme toggle and user interactions
- **RewardsModal.js** – Displays redeemable rewards
- **UtilitiesModal.js** – Floating form to log utility usage
- **StatsSection.js** – Displays charts using Chart.js for visual analytics
- **LeaderboardSection.js** – Ranked display of top-performing users
- **ContentSection.js** – Static information panel

---

## 4. Backend (Django + DRF)

The backend is located in the `backend/` directory and uses Django + Django REST Framework to provide secure REST APIs.

### Key API Endpoints:
- `GET/POST /api/utilities/` – Retrieve or log utility usage
- `GET /api/rewards/` – Fetch list of rewards
- `GET /api/leaderboard/` – Get leaderboard data

### Database Models:
- **Utility**: `user`, `utility_type`, `date`, `units_consumed`
- **Reward**: `title`, `description`, `code`
- **UserProfile**: `user`, `theme`, `total_saved`

---

## 5. React Routes

- `/dashboard` – Displays stats, leaderboard, and content
- `/log-utility` – Page for utility input
- `/rewards` – Displays available rewards
- `/` – Home/login page

---

## 6. CI/CD and Testing

- **GitHub Actions** handle Continuous Integration and Deployment (CI/CD)
- Backend tests defined in `tests.py` to verify:
  - Models
  - API endpoints
  - Business logic reliability
