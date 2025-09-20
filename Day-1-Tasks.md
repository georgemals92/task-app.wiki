# Day 1 Cheatsheet – React + Vite + Tailwind + GitHub Setup

## 1️⃣ Create project folder & initialize Vite + React

```bash
cd C:/Vulcan_Home
npm create vite@latest my-task-app
# Project name: my-task-app
# Framework: React
# Variant: JavaScript
cd my-task-app
```

---

## 2️⃣ Install libraries

```bash
npm install -D tailwindcss@3 postcss autoprefixer
npm install react-router-dom @tanstack/react-query zustand axios
```

> ⚠️ Important: use Tailwind v3 for stable setup.

---

## 3️⃣ Generate Tailwind + PostCSS configs

```bash
npx tailwindcss init -p
```

> If errors occur, try: `npx tailwindcss@latest init -p` or create configs manually.

---

## 4️⃣ Verify and edit configs

**`tailwind.config.cjs`**:

```js
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    "./index.html",
    "./src/**/*.{js,jsx,ts,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
};
```

**`postcss.config.cjs`**:

```js
module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
};
```

> ✅ `content` array is critical; without it, Tailwind purges all classes.

---

## 5️⃣ Setup CSS

**`src/index.css`**:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

**Import in `src/main.jsx`**:

```jsx
import './index.css';
```

---

## 6️⃣ Verify Tailwind is working

**`src/App.jsx`**:

```jsx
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
```

**Run dev server**:

```bash
npm run dev
```

* Open browser: `http://localhost:5173/`
* Check if blue heading and box appear ✅

> Troubleshoot: check `content` array, `index.css` import, and restart dev server.

---

## 7️⃣ Git & GitHub setup

```bash
git init
git checkout -b feature/setup
git add .
git commit -m "Setup TailwindCSS with Vite and installed libraries"
git remote add origin <YOUR_GITHUB_REPO_URL>
git push -u origin feature/setup
```

* Open Pull Request (PR) on GitHub, title: “Setup project with Tailwind + libraries”
* Merge into `main`
* Clean up local branch:

```bash
git checkout main
git pull
git branch -d feature/setup
```

* Optional: delete remote branch:

```bash
git push origin --delete feature/setup
```

---

## 8️⃣ Tips & Notes

* Always check `tailwind.config.cjs` `content` array — most styling issues come from missing entries.
* Tailwind v4 has a different structure; use v3 for tutorials.
* Commit setup changes before adding pages/components.
* Keep branches per feature (e.g., `feature/dashboard`) for future development.

---

### ✅ Day 1 Outcome

* Vite + React project running
* TailwindCSS working
* Key libraries installed (`react-router-dom`, `@tanstack/react-query`, `zustand`, `axios`)
* Project pushed to GitHub, `main` updated, branch cleaned
* Ready to start building pages, layouts, and routing
