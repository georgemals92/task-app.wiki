# Set up and daily tasks

## Day 1
Day 1 Cheatsheet – React + Vite + Tailwind + GitHub Setup
1️⃣ Create project folder & initialize Vite + React
# Navigate to where you want your project
cd C:/Vulcan_Home

# Create new Vite React project
npm create vite@latest my-task-app

# Follow prompts: 
# Project name: my-task-app
# Framework: React
# Variant: JavaScript or JSX (no TypeScript for now)
cd my-task-app

2️⃣ Install libraries
# Styling & utilities
npm install -D tailwindcss@3 postcss autoprefixer

# React libraries for data, state, routing, HTTP
npm install react-router-dom @tanstack/react-query zustand axios


⚠️ Important: use Tailwind v3, not v4, unless you want config-less setup.

3️⃣ Generate Tailwind + PostCSS configs
npx tailwindcss init -p


This creates:

tailwind.config.cjs

postcss.config.cjs

If you get CLI errors on Windows:

Make sure Tailwind is installed (npm list tailwindcss)

Use npx tailwindcss@latest init -p

Or manually create config files (see below)

4️⃣ Verify and edit configs

tailwind.config.cjs:

/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    "./index.html",
    "./src/**/*.{js,jsx,ts,tsx}", // MUST include your JSX files
  ],
  theme: {
    extend: {},
  },
  plugins: [],
};


postcss.config.cjs:

module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
};


✅ The content array is critical — without it, Tailwind purges all classes and styling won’t appear.

5️⃣ Setup CSS

src/index.css:

@tailwind base;
@tailwind components;
@tailwind utilities;


Import it in src/main.jsx:

import './index.css';

6️⃣ Verify Tailwind is working

src/App.jsx test component:

export default function App() {
  return (
    <div className="p-10">
      <h1 className="text-4xl font-bold text-blue-500 mb-4">
        Tailwind is working!
      </h1>
      <div className="bg-blue-500 text-white p-6 rounded-lg">
        Test Box
      </div>
    </div>
  );
}


Run dev server:

npm run dev


Open browser: http://localhost:5173/

Check if blue heading and blue box appear ✅

If not, check:

content array in tailwind.config.cjs

index.css import in main.jsx

Restart dev server (npm run dev)

7️⃣ Git & GitHub setup

Initialize Git locally

git init


Create a feature branch for setup

git checkout -b feature/setup


Add files

git add .


Commit changes

git commit -m "Setup TailwindCSS with Vite and installed libraries"


Push branch to GitHub

git remote add origin <YOUR_GITHUB_REPO_URL>
git push -u origin feature/setup


Open Pull Request (PR) on GitHub

Title: “Setup project with Tailwind + libraries”

Merge into main

Clean up local branch

git checkout main
git pull
git branch -d feature/setup


Delete remote branch (optional)

git push origin --delete feature/setup

8️⃣ Tips & Notes

Always check tailwind.config.cjs content — most styling issues come from a missing entry.

Tailwind v4 has a different structure (no CLI) → use v3 for tutorials/examples.

Commit setup changes before adding pages/components. Keeps history clean.

Keep branches per feature (e.g., feature/dashboard) for future development.

✅ By the end of Day 1, you should have:

Vite + React project working

TailwindCSS fully functional

Key libraries installed (react-router-dom, @tanstack/react-query, zustand, axios)

Project pushed to GitHub, main updated, feature branch cleaned