# What's For Dinner

A small, static single-page app that displays random recipes with ingredients, step-by-step instructions, nutrition facts, and chef tips. Built with plain HTML, CSS and JavaScript — no build step required.

Live demo
- https://mahmod-hamdy.github.io/What-is-for-dinner

Features
- Random recipe picker — click "Try Another Recipe" to load a new recipe.
- Ingredients, Instructions, Nutrition, and Chef's Tips tabs.
- Simple, data-driven recipe list stored in `js/script.js`.
- Responsive layout using Bootstrap and custom CSS.
- Easy to extend: add new recipes by editing the JavaScript array.

Quick start

1. Clone the repo:
   git clone https://github.com/Mahmod-Hamdy/What-is-for-dinner.git

2. Open locally:
   - Option A: Open `index.html` directly in your browser.
   - Option B (recommended for full asset/Fetch support): run a simple HTTP server:
     - Python 3:
       python -m http.server 8000
       then open http://localhost:8000
     - VS Code: Install and use the Live Server extension.

How it works (overview)
- `index.html` renders the UI and includes:
  - `css/` — styling (Bootstrap + custom CSS files)
  - `js/script.js` — data and logic that choose and render recipes
  - `images/` — recipe and UI images
- The app keeps recipes in an in-memory array `arrayOfFood` in `js/script.js`. Each recipe object contains properties used by the UI (image, rate, prepTime, ingredient list, instruction list, nutrition, tips, etc.). Clicking "Try Another Recipe" picks a random index and updates the DOM.

Add or edit recipes
- Open `js/script.js` and update the `arrayOfFood` array. Each entry is an object with fields similar to:

  {
    image: "./images/photo-xxxxx.jpg",
    rate: "4.8",
    review: "(214 reviews)",
    prepTime: "15 min",
    cookTime: "20 min",
    servings: "2 People",
    type: "Easy",
    region: "Italian",
    foodName: "Creamy Chicken Alfredo",
    descriptionOfFood: "Tender chicken with creamy Alfredo sauce over fettuccine pasta",
    ingredient: [
      "2 chicken breasts",
      "200g fettuccine pasta",
      ...
    ],
    instruction: [
      "Cook pasta according to package instructions.",
      ...
    ],
    nutrition: {
      calories: 620,
      protein: 42,
      carbohydrates: 38,
      fat: 32,
      fiber: 3,
      sodium: 780
    },
    tips: {
      tip1: "Use freshly grated parmesan.",
      tip2: "Don't overcook the pasta.",
      ...
    }
  }

- For images, place the file under `images/` and reference it with a relative path (e.g. `./images/my-photo.jpg`).

Project structure
- index.html — main page
- css/
  - bootstrap.min.css (Bootstrap)
  - all.min.css (Font Awesome)
  - layout.css (responsive helpers)
  - style.css (custom styles)
- js/
  - bootstrap.bundle.min.js
  - script.js (recipe data + UI logic)
- images/ — image assets and favicon
- webfonts/ — (if present) fonts used by Font Awesome

Dependencies
- Bootstrap (CSS + JS) — included locally in `css/` and `js/`
- Font Awesome icons — included as `css/all.min.css`
No package manager or build tools required.

Accessibility & notes
- The app uses semantic sections and Bootstrap but could be improved:
  - Add ARIA attributes for tab panels and buttons for screen-reader clarity.
  - Ensure images have descriptive alt text (currently some are generic).
  - Consider keyboard focus styles for interactive elements.

Possible improvements / TODO
- Add search, filter or category browsing.
- Persist saved recipes in localStorage so users can bookmark favorites.
- Replace inline data with JSON file or a small API backend.
- Add unit tests and a minimal build pipeline (optional).
- Add a LICENSE file (currently none detected).

Contributing
- Contributions and suggestions are welcome. Please open an issue or submit a pull request.
- When adding recipes, add images into `images/` and include all required fields (ingredients, instructions, nutrition, tips).

License
- No license file was found in the repository. If you want this project to be open source, consider adding a license such as MIT. Add a `LICENSE` file to the repo to make the chosen license explicit.

Contact
- Repository: https://github.com/Mahmod-Hamdy/What-is-for-dinner
