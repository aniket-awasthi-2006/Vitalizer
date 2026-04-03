# HealthCare Habit Tracker

A modern health and wellness habit tracker built with Next.js, React, and TypeScript.

Track your daily habits, monitor weekly performance, and stay consistent with a responsive dashboard that works across desktop, tablet, and mobile.

## Live Demo & Download

- Live Preview: https://hack-a-sprint.vercel.app

- Download App: https://drive.google.com/file/d/1B2m29DdbpN8maMjKn28GnU_TNtE6T2tq/view?usp=sharing

## Key Features

- Daily dashboard with wellness score ring
- Habit progress tracking with quick increment/decrement controls
- 7-day streak and calendar-style progress view
- Weekly analytics with chart-based trend insights
- Personalized focus insights based on recent performance
- Custom goal/target editing with auto-save
- History view with expandable day-wise breakdown
- Light and dark theme support
- Smooth transitions and micro-interactions with Framer Motion
- Celebration confetti when 100% daily score is reached
- Fully responsive layout (desktop sidebar + mobile bottom nav)
- Local-first data persistence using browser localStorage

## Habits Included

- Hydration
- Sleep
- Activity
- Meals
- Screen Break
- Stress Relief

## Tech Stack

- Next.js `16.2.1`
- React `19.2.4`
- TypeScript
- Tailwind CSS `v4` (project-ready)
- Framer Motion
- Recharts
- Lucide React icons
- canvas-confetti

## Project Structure

```text
app/
  layout.tsx
  page.tsx
  globals.css
components/
  HealthApp.tsx
  TodayDashboard.tsx
  WeeklyInsights.tsx
  GoalsScreen.tsx
  HistoryScreen.tsx
  ...
lib/
  storage.ts
  scoring.ts
  insights.ts
  ThemeContext.tsx
  useBreakpoint.ts
  ...
public/
```

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Run development server

```bash
npm run dev
```

Open `http://localhost:3000` in your browser.

### 3. Build for production

```bash
npm run build
```

### 4. Start production server

```bash
npm run start
```

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build production bundle
- `npm run start` - Start production server
- `npm run lint` - Run ESLint

## Data & Storage

This app stores user progress and targets in browser `localStorage`.

- No backend is required
- Data is saved per browser/device
- Recent history is retained (up to 30 days in storage logic)

## Customization

You can customize the tracked habits and defaults in:

- `lib/storage.ts` (`HABIT_DEFINITIONS`)

Update values like:

- label and description
- default target
- step and max values
- colors and glow styles

## Deployment

You can deploy this app on platforms like:

- Vercel
- Netlify
- Any Node-compatible hosting

After deployment, update the README links in the `Live Demo & Download` section.

## Roadmap Ideas

- Auth + cloud sync
- Notifications/reminders
- PWA install support
- Export reports
- More advanced insights and recommendations

## License

Add your preferred license here (for example: MIT).
