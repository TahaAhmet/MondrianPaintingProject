# 🎨 Mondrian Painting Project

This project is based on an artwork generated with Mondriaan Meets CSS Grid (https://mondriaanmeetscssgrid.netlify.app/).
I first used the site to create a Mondrian-style painting, and then recreated that artwork entirely by myself using HTML, CSS Grid, and Flexbox.
The goal was to practice modern CSS layout techniques while reproducing the geometric abstraction style of Dutch painter Piet Mondrian.

---

## 📂 Project Structure

```
├── index.html   # Main HTML file – contains the structure of the grid
├── styles.css   # Stylesheet – handles layout, colors, and Mondrian's aesthetic
```

---

## 🚀 How to Run

1. Clone or download this repository:
   ```bash
   git clone https://github.com/TahaAhmet/MondrianPaintingProject.git
   ```
2. Open the project folder.  
3. Launch the `index.html` file in any modern web browser.  
4. You’ll see a Mondrian-inspired painting rendered on the screen.

---

## 🖌️ Technical Details

- **HTML (`index.html`)**
  - Contains a `.container` div that serves as the grid canvas.  
  - Multiple `.item` divs are used as “tiles” representing different colored rectangles.  
  - Each tile is assigned a class (`yellow1`, `blue1`, `red`, etc.) to apply unique styles.

- **CSS (`styles.css`)**
  - Uses **CSS Grid Layout** to divide the canvas into rows and columns, replicating Mondrian’s strict geometry.  
  - **Black lines** are achieved through grid gaps and background color.  
  - Colors include:
    - **Red (`#E72F24`)**
    - **Blue (`#004592`)**
    - **Yellow (`#F9D01E`)**
    - **White/Neutral (`#F0F1EC`)**
  - Each colored tile is positioned precisely using `grid-area` or `grid-row` properties to recreate the iconic Mondrian arrangement.

---

## 📸 Preview

When opening `index.html` in a browser, you’ll see a composition of rectangles styled in Mondrian’s signature palette of **red, yellow, blue, white, and black**.

---

## 📜 License

This project is created for **educational and artistic purposes** and is free to use, modify, and share.
