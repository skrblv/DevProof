# 🚀 DevProof: Gamified IT Certification Platform

<div align="center">
  <p><em>Prove your coding skills. Not just your resume.</em></p>
</div>

<div align="center">
  <!-- Замени ссылки на нужные бейджи, если хочешь -->
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=green" alt="Django" />
  <img src="https://img.shields.io/badge/Python-FFD43B?style=for-the-badge&logo=python&logoColor=blue" alt="Python" />
</div>

<br />

## 📖 The Story: Why DevProof?

Every year, millions of people start learning to code. However, the drop-out rate is incredibly high. Traditional online courses rely heavily on passive video lectures and long texts, which fail to keep students engaged. 

On the other side of the industry, recruiters and technical leads spend weeks filtering candidates. Why? Because a standard resume or a completion certificate from a typical online course doesn't prove actual coding ability. 

**The Problem:** There is a massive gap in **engagement** during the learning process and a lack of **trust** in skill verification during the hiring process.

## 💡 The Solution

**DevProof** was built to bridge this gap. It is an educational platform that combines the highly engaging, gamified learning loop of apps like **Duolingo** with the rigorous, standardized testing approach of exams like **IELTS/TOEFL**.

Instead of watching videos, users learn by doing. They progress through an interactive Skill Tree, complete bite-sized lessons with live coding exercises, and earn XP. Once they are ready, they take a dynamically generated Certification Test to prove their skills and earn a verifiable certificate.

## ✨ Key Features

- **🌳 Interactive Skill Tree:** A visual, game-like progression map where users unlock new concepts step-by-step.
- **🎮 Gamified Learning Loop:** Features include Experience Points (XP), user levels, a "Streak" system to encourage daily practice, and collectible Badges for specific achievements.
- **💻 Real-time Code Execution:** Users write code directly in the browser (with syntax highlighting via Prism.js). The Python backend safely executes and validates the output.
- **⚡ 7+ Task Types:** Including Multiple Choice, True/False, Text Input, Fill-in-the-Blank, Code Constructor, and an intense **Speed Typing** challenge with live WPM and Accuracy tracking.
- **🏆 Standardized Certification:** A final exam that pulls a random subset of questions from a large Question Bank, ensuring every test attempt is unique and fair.
- **🤝 Social & Competitive:** A global Leaderboard, user profiles with detailed ECharts statistics (Radar charts, GitHub-style activity heatmaps), and a system to add friends and send direct coding **Challenges**.
- **🌗 Seamless Dark Mode:** Fully integrated dark/light theme switching built with Tailwind CSS variables and optimized to prevent FOUC (Flash of Unstyled Content).

## 🛠 Tech Stack & Architecture

I built DevProof as a Full-Stack application, focusing on modern architecture and scalability.

### **Frontend:**
- **React.js & TypeScript:** For a robust, type-safe user interface.
- **Vite:** For lightning-fast build times and HMR.
- **Feature-Sliced Design (FSD):** A strict architectural methodology (shared, entities, features, widgets, pages) that makes the codebase highly modular, maintainable, and easy to navigate.
- **Zustand:** For lightweight, boilerplate-free global state management (handling auth and user progress).
- **Tailwind CSS (v4):** Used extensively with custom CSS variables for a highly responsive and themed UI.
- **Framer Motion:** For fluid, complex animations (like the custom transition screen and progress bars).
- **ECharts for React:** For rendering complex data visualizations in the user dashboard.

### **Backend:**
- **Python & Django:** The core framework chosen for its reliability and built-in features.
- **Django REST Framework (DRF):** To build a clean, secure API.
- **JWT Authentication:** Implemented via Djoser and Simple JWT for secure, stateless user sessions with token rotation.
- **Safe Code Execution Environment:** Custom backend logic utilizing Python's `exec()` with restricted built-ins to safely evaluate user-submitted code snippets.
- **SQLite:** Used for rapid development and the MVP phase.

## 🚀 Installation & Setup

Want to run DevProof locally? Follow these steps:

### Prerequisites
- Node.js (v18+)
- Python (3.10+)

### 1. Clone the repository
```bash
git clone https://github.com/skrblv/DevProof.git
cd devproof
```

### 2. Backend Setup
```bash
cd backend
# Create a virtual environment
python -m venv venv

# Activate the virtual environment
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt # (Make sure you create this file based on the packages we installed)

# Run migrations to set up the database
python manage.py makemigrations
python manage.py migrate

# Create a superuser for the admin panel
python manage.py createsuperuser

# Load sample test questions (Fixture)
python manage.py loaddata python_questions

# Start the server
python manage.py runserver
```
*The backend will run on `http://127.0.0.1:8000/`*

### 3. Frontend Setup
Open a **new terminal window**.
```bash
cd frontend

# Install dependencies
npm install

# Start the Vite development server
npm run dev
```
*The frontend will run on `http://localhost:5173/`*

## 🗺 Roadmap (Future Plans)

- [ ] Implement actual PDF Certificate generation upon passing the test.
- [ ] Add an "AI Mentor" feature to explain coding mistakes to users using LLM APIs.
- [ ] Expand the Question Bank for advanced Python topics and new languages (JavaScript, Go).
- [ ] Migrate the database from SQLite to PostgreSQL for production readiness.
- [ ] Implement CI/CD pipelines and deploy to AWS/Vercel.

## 📞 Contact

- Email: raimjanovbaitur77@gmail.com
- Portfolio: https://skrblv.github.io

---
*If you like this project, please consider giving it a ⭐!*
