# CoreFit Gym | Premium Fitness Destination Landing Page

A high-performance, dark-themed, ultra-premium responsive landing page for **CoreFit Gym** located in Mira Road, Mumbai. This page is built with bold typography (Bebas Neue, Barlow), vibrant orange accents (`#FF5C00`), modern glassmorphism components, custom dual-cursor cursor interactions, and highly reactive layouts.

---

## 🔥 Features & Polish

1. **Bold Industrial Aesthetic**: Designed with an athletic color palette featuring high-contrast orange hues, obsidian backgrounds, and clean border guidelines.
2. **Infinite Interactive Gym Marquee**: A fast, seamless ticker highlighting athletic programs (Strength Training, Cardio Blast, CrossFit, Zumba, etc.).
3. **Animated Count-up Stats**: Interactive counters detailing active members and Google Ratings that activate dynamically on scroll.
4. **World-Class Facilities & Trainers Grid**: A detailed, card-based section with micro-animations and clean overlays highlighting trainer roles and specializations.
5. **Dynamic Membership Pricing Grid**: 3 flexible tiers featuring a highlighted "Most Popular" plan with custom ribbons.
6. **Fully Integrated Maps & Opening Hours**: A complete, dark-inverted styled Google Map locating CoreFit Gym near Golden Nest Circle, Golden Nest Rd, beside Kadal Restaurant.

---

## 🛠️ Solved Bugs & Quality-of-Life Updates

- **Fixed Desktop Double Cursor Bug**: Removed the browser default pointer by setting `body { cursor: none; }` and correctly overriding it to `body { cursor: auto; }` on responsive touchscreen viewports. This solves the cheap look of double cursors appearing simultaneously.
- **Fixed Exponential Cursor Hover Growth & Flickering**:
  - *Problem*: The original mouse hover script appended scaling styles (`cursor.style.transform += ' scale(2)'`) infinitely without resetting it. Furthermore, any subtle movement during hover completely reset the scale due to `mousemove` coordinates overwriting the transform property.
  - *Fix*: Decoupled absolute coordinates positioning (`left` / `top` in pixels) from the transform scaling rules. Hover states now scale up and down beautifully, smoothly, and without any jumpiness or scaling conflicts!
- **Fixed Inactive Counter Animations**: Swapped hardcoded static statistics for dynamic numeric elements hooked up to a custom `statObserver` intersection observer.
- **Restored Broken Images**: Replaced local broken upload paths (`/mnt/user-data/uploads/Screenshot...`) with beautiful, high-resolution Unsplash fitness graphics.
- **Fixed Trainer CSS Syntax Error**: Removed a stray invalid rule (`group: true;`) under the `.trainer-card` stylesheet.

---

## 🚀 How to Host & View Locally

This project is completely static and self-contained in a single file:

1. Double-click the `index.html` file to run it immediately in any standard browser.
2. Alternatively, launch a quick python local server:
   ```bash
   python -m http.server 8000
   ```
   Then view it at `http://localhost:8000`.

---

## 📤 Push this Project to GitHub

To upload this gym website workspace to your GitHub profile, please execute these terminal commands:

1. Create a new repository on [GitHub](https://github.com/new). Name it `corefit-gym` and do **not** check any setup options (keep it completely empty).
2. Copy the remote URL (HTTPS or SSH) provided by GitHub.
3. Open your terminal or Command Prompt inside the `C:\Users\aryan\.gemini\antigravity-ide\scratch\corefit-gym` folder and execute:
   ```bash
   # Add your new remote repository URL
   git remote add origin https://github.com/aryansingh7666/corefit-gym.git

   # Rename branch to modern main
   git branch -M main

   # Push the repository to GitHub
   git push -u origin main
   ```
