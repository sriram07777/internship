# InternHub — Responsive Internship Board

**Tagline:** *Find Your Opportunity. Build Your Future.*

**InternHub** is a modern, accessible, and beginner-friendly responsive internship portal built purely with **HTML5, CSS3, Vanilla JavaScript, and JSON** (no frontend frameworks or CSS libraries). Students and early-career job seekers can search internships by title or company, filter by domain and work mode, save favourite roles in `localStorage`, and submit internship applications through an accessible modal dialog.

## Links

- **Live Demo URL:** `https://<your-username>.github.io/InternHub/` *(Replace with your deployed GitHub Pages URL)*
- **GitHub Repository URL:** `https://github.com/<your-username>/InternHub` *(Replace with your repository URL)*

## Main Features

- **Clean Navy & White UI:** Responsive sticky navigation bar (`Home`, `Internships`, `About`, `Contact`), hero search section, dynamic statistics, and modern internship cards.
- **Dynamic Statistics:** Automatically computes and displays **Total Internships**, **Companies**, and **Available Domains** from `internships.json`.
- **Real-Time Search:** Instant search filtering by internship title or company name, plus full form submission support.
- **Multi-Facet Filtering:**
  - **Domain Filter:** Web Development, UI/UX Design, Python, Java, Data Science, Digital Marketing.
  - **Work Mode Filter:** Remote, On-site, Hybrid, and All Modes.
  - **Saved Internships View:** Dedicated toggle button with a live counter badge to view bookmarked roles.
  - **Reset Filters:** One-click button to clear search text and all active filters.
- **Persistent Bookmarks & Applications (`localStorage`):** Save/unsave favourite internships and track applied roles across browser reloads.
- **Accessible Application Modal & Contact Form:** Native `<dialog>` modal with input validation, keyboard Escape handling, focus restoration, and polite status announcements (`aria-live="polite"`).
- **Resilient Loading, Empty & Error States:** Loading indicator, clear empty-state message (*"No internships found. Try changing your search or filters."*), and recoverable error state with a **Retry** button.
- **Responsive & Accessible:** Semantic HTML5 landmarks, `<label for>` bindings, visible `:focus-visible` rings, keyboard navigation, and zero horizontal overflow across Mobile (`320px–480px`), Tablet (`481px–768px`), and Desktop (`769px+`).

## Technologies Used

- **HTML5** — Semantic structure, `<template>`, native `<dialog>`
- **CSS3** — Custom properties, CSS Grid, Flexbox, responsive media queries, `prefers-reduced-motion`
- **Vanilla JavaScript (ES6+)** — `fetch()` API, schema validation, safe DOM rendering (`textContent`), `localStorage`
- **JSON** — Structured sample dataset (`internships.json`) with 14 fictional internship listings

## Folder Structure

```text
InternHub/
│
├── index.html
├── style.css
├── script.js
├── internships.json
├── README.md
│
└── screenshots/
    └── project-preview.png
```

## Installation & Running Locally

Because browsers restrict `fetch("internships.json")` when opening `index.html` directly via `file://`, serve the project using a local web server.

### Option 1: Using VS Code Live Server (Recommended for Beginners)

1. Download or clone this repository and open the `InternHub` folder in **Visual Studio Code**.
2. Open the **Extensions** view (`Ctrl+Shift+X`) and install **Live Server** (by Ritwick Dey).
3. Right-click `index.html` in the VS Code Explorer and click **Open with Live Server**.
4. Your default browser will open `http://127.0.0.1:5500/index.html`.

### Option 2: Using Python or Node.js

```bash
# Navigate into the InternHub folder
cd InternHub

# Start a local server with Python 3
python -m http.server 8080
```

Or using Node.js:

```bash
npx serve .
```

Then open `http://localhost:8080` (or the URL printed in your terminal).

## Deploying to GitHub Pages

1. Create a new public repository named `InternHub` on [GitHub](https://github.com).
2. Initialize Git inside your `InternHub` folder and push your files:

   ```bash
   cd InternHub
   git init
   git add .
   git commit -m "Initial commit: InternHub responsive internship board"
   git branch -M main
   git remote add origin https://github.com/<your-username>/InternHub.git
   git push -u origin main
   ```

3. On GitHub, open your repository and go to **Settings** → **Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then click **Save**.
6. Wait 1–2 minutes for deployment to finish, then visit `https://<your-username>.github.io/InternHub/`.

## Screenshots

### Desktop Preview (`1280px`)

![InternHub Desktop Preview](screenshots/project-preview.png)
