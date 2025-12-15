# Digital Stopwatch

A simple web-based **Digital Stopwatch** application built using **HTML, CSS, and JavaScript**. This project demonstrates basic DOM manipulation, event handling, and time-based functions in JavaScript.

---

## Features

* Start, pause, and reset stopwatch controls
* Displays time in **hours : minutes : seconds : milliseconds**
* Clean and minimal user interface
* Responsive center-aligned layout

---

## Project Structure

```
Digital-Stopwatch/
│
├── index.html   # Main HTML structure
├── style.css    # Styling and layout
└── app.js       # Stopwatch logic and event handling
```

---

## Technologies Used

* **HTML5** – Page structure
* **CSS3** – Styling and layout
* **JavaScript (ES6)** – Stopwatch functionality

---

## How It Works

* The stopwatch uses `setInterval()` to update time every 10 milliseconds.
* Time is calculated using JavaScript's `Date` object based on elapsed milliseconds.
* Button clicks are detected using a single `click` event listener on the document.
* The stopwatch can be:

  * **Started** to begin counting
  * **Paused** to stop temporarily
  * **Reset** to clear time back to `00:00:00:00`

---

## How to Run the Project

1. Download or clone the project files.
2. Ensure all files (`index.html`, `style.css`, `app.js`) are in the same folder.
3. Open `index.html` in any modern web browser.

No additional setup or dependencies are required.

---

## Screenshot (Optional)

![alt text](image.png)

---

## Author

**Ronnet**

---

## License

This project is open-source and free to use for learning and educational purposes.
