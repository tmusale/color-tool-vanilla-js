# 🎨 Vanilla JS Color Tool

A functional and interactive color manipulation tool built with Vanilla JavaScript. This project allows users to input hex codes and generate a spectrum of lightened or darkened variations in real-time.

[**✨ View Live Demo**](INSERT_YOUR_LINK_HERE)

---

## 📖 Table of Contents
* [Features](#-features)
* [How it Works](#-how-it-works)
* [Tech Stack](#-tech-stack)
* [Key Learnings](#-key-learnings)
* [Installation](#-installation)

---

## 🚀 Features
* **Hex Validation:** Checks if the input is a valid 3 or 6-character hex code.
* **Live Preview:** Instantly updates the background and text color as you type or slide.
* **Lighten/Darken Modes:** Toggle between lightening or darkening your base color.
* **Range Slider:** Control the intensity of the color shift (0% to 100%).
* **Responsive Design:** Works seamlessly across mobile, tablet, and desktop screens.

---

## ⚙️ How it Works
1.  **Input:** Enter a Hexadecimal color code (e.g., `#007bff`).
2.  **Conversion:** The app converts the Hex string into **RGB** (Red, Green, Blue) values using `parseInt(hex, 16)`.
3.  **Calculation:** Based on the slider percentage, the app adjusts the RGB values higher (lighten) or lower (darken).
4.  **Output:** The modified RGB values are converted back into a Hex string and displayed on the UI.

---

## 🛠️ Tech Stack
* **HTML5:** Semantic markup.
* **CSS3:** Custom styling, including transitions and Flexbox.
* **JavaScript (ES6+):** * DOM Manipulation
    * Hex-to-RGB / RGB-to-Hex logic
    * Event Listeners (input, click, change)

---