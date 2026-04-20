# ShoPperZ – Responsive E-Commerce Website

ShoPperZ is a responsive front-end e-commerce website built using HTML, CSS, and Vanilla JavaScript.  
The project focuses on clean UI, responsive navigation, and interactive product search functionality.

---

## Features

### Responsive Navigation
- Desktop and mobile-friendly header
- Hamburger menu for mobile devices
- Auto-close mobile menu on link click

### Working Menu Links
- HOME → Hero section
- SHOP → Home section
- OUR PRODUCTS → Products listing
- CONTACT US → Footer section
- ABOUT US → Brand/About section

Navigation uses anchor-based scrolling without changing existing class or id structures.

---

### Live Product Search
- Real-time product filtering as user types
- Automatically scrolls to the products section
- Displays only matching products
- Shows “No product found” message if no match exists
- Restores all products when search input is cleared

---

### UI & Design
- Clean and modern layout
- Hover effects and transitions
- CSS variables used for consistent theming
- Fully responsive product grid

---

## Tech Stack

- HTML5 – Structure  
- CSS3 – Styling, responsiveness, variables  
- JavaScript (Vanilla JS) – Interactivity  
- Ionicons – Icons  

---

## Project Structure
ShoPperZ│
        ├── index.html
        ├── style.css
        ├── script.js
        └── README.md

---

## How It Works

### Search Logic
- JavaScript listens to keyboard input
- Filters products by name
- Scrolls to products section using scrollIntoView()
- Handles empty state with a “No product found” message

### Menu Logic
- Mobile menu toggled using class manipulation
- Links scroll smoothly to page sections
- Menu closes automatically after navigation (mobile UX)

---

## Key Learning Outcomes

- DOM manipulation without frameworks
- Clean separation of structure, style, and logic
- Improved UX with auto-scroll and empty-state handling
- Writing scalable CSS using variables
- Building interview-ready frontend projects

---

## Future Enhancements (Optional)

- Add shopping cart functionality
- Add product categories & filters
- Add backend integration
- Improve accessibility (ARIA labels)
- Add animations and loaders

---

## Author

ShoPperZ  
A front-end e-commerce UI project created for learning, practice, and portfolio use.

---

If you like this project, feel free to star it and use it for learning!