# Code Learning Assistant Web App

## Overview

A gamified code learning platform that feels like a game instead of a classroom. The app features an eye-catching homepage, gamified learning features, friend & streak sharing system, and interactive navigation where every button or card redirects the user into actual tasks and challenges.

## Features

### 🔹 Homepage (Landing Page)
- Hero section with bold tagline: "Learn to Code. Play to Master."
- Animated/futuristic background with falling code elements
- Interactive mini-terminal that responds to user input
- CTA button: "🚀 Start Mission" → redirects to /tasks
- Feature cards with clickable redirects to different sections
- Fun robot mascot to guide the user

### 🔹 Core Learning Features
- Interactive Coding Playground (in-browser code editor with run button)
- Step-by-step challenges from beginner → advanced
- Hints & nudges (instead of direct answers)
- Progress dashboard (XP, levels, streaks, badges)

### 🔹 Interactive Navigation
- Smooth navigation using React Router
- Routes include:
  - /tasks → list of coding challenges in cards
  - /challenge/:id → individual challenge page with editor
  - /progress → user dashboard with streaks and completed tasks
  - /friends → friends list + leaderboard
  - /buddy → coding buddy progress + streak sharing

### 🔹 Gamification Features
- XP, levels, and unlockable badges
- Achievements (e.g., "100 lines coded", "7-day streak")
- Leaderboards (global + friends)
- Story mode with themed missions
- Mini-games: debugging puzzles, code shuffle, typing speed challenges

### 🔹 Friends & Social Features
- Add/search friends by username or email
- Friend leaderboard (compare XP, streaks, levels)
- Send & accept friend challenges
- Real-time collaborative coding room
- Chat + emoji reactions on code solutions

### 🔹 Streak Sharing & Buddy System
- Friends can view your progress and streaks
- Notifications when you hit milestones or break streaks
- Cheer & nudge system (friends send 🔥 🎉 👏)
- Buddy Mode: Pair with a friend → duo streak rewards
- Privacy controls (share full progress, streak only, or private)

## Tech Stack

- **Frontend**: React with TypeScript
- **UI Library**: Material-UI (MUI)
- **Routing**: React Router
- **Animations**: Framer Motion
- **Styling**: CSS-in-JS with MUI styled components

## Project Structure

```
code-learning-app/
├── public/
│   ├── index.html
│   └── manifest.json
├── src/
│   ├── assets/
│   ├── components/
│   │   └── Navbar.js
│   ├── pages/
│   │   ├── HomePage.js
│   │   ├── TasksPage.js
│   │   ├── ChallengePage.js
│   │   ├── ProgressPage.js
│   │   ├── FriendsPage.js
│   │   └── BuddyPage.js
│   ├── App.js
│   ├── index.js
│   └── index.css
└── package.json
```

## Setup Instructions

### Prerequisites

- Node.js and npm installed on your machine

### Installation

1. Clone the repository
   ```
   git clone <repository-url>
   cd code-learning-app
   ```

2. Install dependencies
   ```
   npm install
   ```

3. Start the development server
   ```
   npm start
   ```

4. Open your browser and navigate to `http://localhost:3000`

## Future Enhancements

- Daily coding quests
- Unlockable themes (retro terminal, neon cyberpunk, pastel minimal)
- AI Mentor Mode (personalized hints + explanations)
- Coding squads (team-based challenges + group leaderboard)

## License

MIT