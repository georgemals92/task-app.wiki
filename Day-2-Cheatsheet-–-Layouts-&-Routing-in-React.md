## **Goal:**

* Create a reusable layout component
* Implement React Router for multiple pages
* Keep folder structure clean and scalable

---

Preliminary Notes

* Vite includes a minimal CSS reset and sometimes default styles that may affect Tailwind utilities.
* Recommendation: Clean up App.css or any default CSS from Vite.
* Tailwind already includes a modern reset via @tailwind base, so you do not need an additional global CSS reset unless you want a very specific one.
* Remove unused Vite styles to prevent conflicts, e.g., App.css default classes.

## **1️⃣ Folder structure for components and pages**

```
src/
├─ components/      # Reusable UI components (buttons, cards, navbars)
├─ layouts/         # Layout components (MainLayout, AuthLayout, etc.)
├─ pages/           # Each page of the app
│  ├─ Home.jsx
│  ├─ Dashboard.jsx
│  └─ About.jsx
├─ App.jsx
└─ index.css
```

> Note: Keeping layouts separate ensures multiple pages can share the same structure.

---

## **2️⃣ Install React Router**

Already done in Day 1:

```bash
npm install react-router-dom
```

Import in `App.jsx`:

```jsx
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom';
```

---

## **3️⃣ Create a Layout Component**

Example: `layouts/MainLayout.jsx`

```jsx
import React from 'react';
import Navbar from '../components/Navbar';

export default function MainLayout({ children }) {
  return (
    <div className="min-h-screen flex flex-col">
      <Navbar />
      <main className="flex-1 p-4">
        {children}
      </main>
    </div>
  );
}
```

> Use `children` to render whatever page is using this layout.

---

## **4️⃣ Create sample pages**

**`pages/Home.jsx`**

```jsx
export default function Home() {
  return <h1 className="text-3xl font-bold text-blue-500">Home Page</h1>;
}
```

**`pages/About.jsx`**

```jsx
export default function About() {
  return <h1 className="text-3xl font-bold text-green-500">About Page</h1>;
}
```

---

## **5️⃣ Wire up Routing in App.jsx**

```jsx
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom';
import MainLayout from './layouts/MainLayout';
import Home from './pages/Home';
import About from './pages/About';

export default function App() {
  return (
    <Router>
      <Routes>
        <Route element={<MainLayout />}>
          <Route path="/" element={<Home />} />
          <Route path="/about" element={<About />} />
        </Route>
      </Routes>
    </Router>
  );
}
```

> We are using **nested routes** so `MainLayout` wraps all pages automatically.

---

## **6️⃣ Optional: Navbar Component**

**`components/Navbar.jsx`**

```jsx
import { Link } from 'react-router-dom';

export default function Navbar() {
  return (
    <nav className="bg-gray-800 text-white p-4 flex space-x-4">
      <Link to="/">Home</Link>
      <Link to="/about">About</Link>
    </nav>
  );
}
```

> Clicking links updates the page without a full reload.

---

## **7️⃣ Test the app**

```bash
npm run dev
```

* Visit `/` → should see Home page inside MainLayout
* Visit `/about` → should see About page inside MainLayout
* Navbar should persist across pages

---

## **8️⃣ Tips & Notes**

* Always wrap pages with a **layout** instead of repeating components on each page.
* Keep **components** generic; layouts handle structure.
* Use nested routes for more complex layouts (e.g., dashboard sidebar).
* Use Tailwind for consistent styling across pages.
* Future features (e.g., authentication, dashboard) can create separate layouts (AuthLayout, DashboardLayout).

---

✅ **Day 2 Outcome**

* Scalable folder structure with `layouts`, `pages`, and `components`
* Reusable `MainLayout` component
* React Router properly configured with nested routes
* Navbar persists across pages
* Ready for adding new pages, dynamic routing, or protected routes
