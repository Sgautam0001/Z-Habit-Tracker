# ⚡ Zorven Habit Tracker

A clean, modern habit tracking web app with gamification — built with **React + Vite**.  
All data is stored locally in your browser using **localStorage**, so it works **offline** and keeps your habits **private** (no backend needed).

> ✅ Live Demo: **Coming soon** (will be added after deployment)

<!-- Optional: add a screenshot later -->
<!-- ![Zorven Habit Tracker Screenshot](./assets/screenshot.png) -->

## 📋 Table of Contents

- [✨ Features](#-features)
- [🛠️ Tech Stack](#️-tech-stack)
- [🚀 Quick Start](#-quick-start)
- [📚 Documentation](#-documentation)
- [🌐 Deployment](#-deployment)
- [🎮 Usage](#-usage)
- [📈 Gamification Features](#-gamification-features)
- [🏗️ Project Structure](#️-project-structure)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [🙏 Acknowledgements](#-acknowledgements)

## ✨ Features

- **🎨 Modern UI**: Clean layout, smooth transitions, and polished visuals
- **🎯 Add / Edit / Delete Habits**: Manage your habit list easily
- **✅ Daily Checklist**: Mark habits complete with satisfying feedback
- **🔥 Streak Tracking**: Track consistency and keep the streak alive
- **📊 Progress Visualization**: Progress bar with completion-based styling
- **📅 Calendar View**: Monthly calendar showing completion history
- **📈 Statistics Dashboard**: Completion rates, top habits, charts, and insights
- **💾 Data Management**: Export/import your data and clear all storage
- **💬 Motivational Messages**: Encouragement based on your daily progress
- **🎭 Random Icons**: Each habit gets a fun emoji icon
- **💾 Local Storage**: Data persists between sessions without a backend
- **📱 Responsive Design**: Works well on desktop and mobile
- **⚡ Smooth Animations**: Hover effects, fade-ins, and completion celebrations

## 🛠️ Tech Stack

- **Frontend**: React + Vite
- **Styling**: TailwindCSS
- **Data Storage**: Browser localStorage
- **Language**: JavaScript (ES6+)
- **Icons**: Unicode emojis (cross-platform)

## 🚀 Quick Start

```bash
# install dependencies
npm install

# start development server
npm run dev
Then open http://localhost:5173 in your browser.

📖 For detailed setup and troubleshooting, see INSTALLATION.md.

📚 Documentation

INSTALLATION.md — Complete installation and setup guide

README.md — Project overview and usage (this file)

🌐 Deployment

Deployment instructions will be added once the live demo is published.

Suggested options:

GitHub Pages (via GitHub Actions)

Vercel

Netlify

🎮 Usage

The app includes 4 sections via the top navigation tabs:

🎯 Habits

Add a habit with name/description

Click the icon to mark today as completed

Track streaks and progress

Edit or delete habits anytime

📅 Calendar

Monthly completion history

Visual indicators for daily completion level

Navigate between months and jump to today

📊 Stats

Total habits, active habits, longest streak, monthly completion rate

Top habits and recent progress charts

💾 Data

Export backup (JSON)

Import backup (restore)

Clear all data

📈 Gamification Features

🎯 Achievement Badges (based on streaks)

🎨 Dynamic progress styling

✨ Celebration animations

💬 Motivational messages

🎭 Emoji icons for habits

🏗️ Project Structure
src/
├── components/
│   ├── AddHabitForm.jsx
│   ├── CalendarView.jsx
│   ├── DataExport.jsx
│   ├── HabitItem.jsx
│   ├── HabitList.jsx
│   ├── ProgressBar.jsx
│   └── StatisticsDashboard.jsx
├── hooks/
│   └── useLocalStorage.js
├── App.jsx
├── index.css
└── main.jsx
public/

🤝 Contributing

Contributions are welcome!

Fork the repo

Create a branch: git checkout -b feature/your-feature-name

Commit: git commit -m "Add your feature"

Push: git push origin feature/your-feature-name

Open a Pull Request

Ideas

🌙 Dark mode toggle

🔔 Optional reminders (notifications)

📊 More analytics (weekly/monthly trends)

🗂️ Habit categories

📤 Export to CSV / PDF

🔄 Habit templates

📄 License

This project is licensed under the MIT License — see the LICENSE
 file.

🙏 Acknowledgements

Built with Vite and React

Styled with TailwindCSS

Inspired by habit tracking apps focused on simplicity and consistency


If you want, tell me your **GitHub username + repo name**, and I’ll also update the README with the correct future demo URL format (GitHub Pages / Vercel) so later you just replace one line.