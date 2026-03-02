# Atman Food - Restaurant Website

A modern and responsive restaurant website built with HTML, CSS, and JavaScript. This project showcases a fast food restaurant with a clean, professional design and interactive user experience.

---

## 📋 Table of Contents

- [Project Description](#project-description)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [JavaScript Code Explanation](#javascript-code-explanation)
- [How to Use](#how-to-use)

---

## 📝 Project Description

**Atman Food** is a responsive restaurant website designed for a fast food delivery service. The website features:
- An attractive landing page with hero section
- Information about restaurant services
- Customer testimonials
- Mobile app download section
- Navigation menu with smooth scrolling
- Social media links in the footer

The website is designed to be fully responsive and works seamlessly on desktop, tablet, and mobile devices.

---

## ✨ Features

- **Responsive Design**: Works perfectly on all screen sizes (desktop, tablet, mobile)
- **Smooth Navigation**: Fixed navbar with scroll effects
- **Scroll Effects**: Navbar changes appearance on scroll
- **Mobile Menu Toggle**: Hamburger menu for mobile devices
- **Scroll-to-Top Button**: Quick navigation back to top of page
- **Smooth Scrolling**: Navigation links scroll smoothly to sections
- **Modern UI**: Clean and professional design with gradient overlays
- **Social Media Integration**: Footer with social media icons
- **Call-to-Action Buttons**: Multiple action buttons throughout the page

---

## 🛠️ Technologies Used

- **HTML5**: Semantic markup structure
- **CSS3**: Styling, flexbox layout, animations, and responsive design
- **JavaScript (ES6)**: Interactive functionality and DOM manipulation
- **Remix Icon**: Icon library for navigation and social media icons (CDN)
- **Google Fonts**: Typography using "Lato" and "Playwrite CU" fonts

---

## 📦 Installation

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- A text editor or IDE (VS Code recommended)

### Steps

1. **Clone or Download the Repository**
   ```bash
   git clone <repository-url>
   cd Restaurant-website
   ```

2. **Open the Project**
   - Navigate to the project folder
   - Open `index.html` in your web browser

3. **No Additional Setup Required**
   - All dependencies are loaded from CDN (Remix Icon, Google Fonts)
   - No build process or npm packages needed

---

## 📁 Project Structure

```
Restaurant-website/
│
├── index.html           # Main HTML file with structure
├── index.js             # JavaScript file with interactive features
├── style.css            # CSS file with styling and responsive design
├── README.md            # This file
│
└── img/                 # Image assets folder
    ├── log.png          # Restaurant logo
    ├── bg.jpg           # Hero section background
    ├── pic1.png         # Service 1 icon
    ├── pic2.png         # Service 2 icon
    ├── pic3.png         # Service 3 icon
    ├── pic4.jpg         # Customer testimonial image
    ├── pic5.jpg         # Customer testimonial image
    ├── pic6.jpg         # Customer testimonial image
    ├── pic7.jpg         # Customer testimonial image
    └── right.png        # App download section image
```

---

## 💻 JavaScript Code Explanation

The project contains three main interactive features in `index.js`. Here's a detailed explanation of each:

### **1. Navbar Scroll Effect**

```javascript
window.addEventListener('scroll', function(){
    let navbar = document.querySelector('.navbar');
    if(this.window.scrollY > 20){
        navbar.classList.add('scrolled')
    }else{
        navbar.classList.remove('scrolled')
    }
});
```

**What it does:**
- Detects when the user scrolls down the page
- Changes the navbar appearance after scrolling 20 pixels
- Creates a visual feedback effect for user navigation

**How it works:**
- `window.addEventListener('scroll', function(){})`: Listens for scroll events on the page
- `window.scrollY`: Gets the number of pixels scrolled vertically
- `if(this.window.scrollY > 20)`: Checks if user has scrolled more than 20 pixels
- `navbar.classList.add('scrolled')`: Adds the 'scrolled' CSS class which changes the navbar style (adding black background and shadow)
- `navbar.classList.remove('scrolled')`: Removes the class when back at the top

**CSS Effect (in style.css):**
```css
.navbar.scrolled{
    background-color: #000;
    box-shadow: rgba(0,0,0,0.35) 0 5px 15px;
}
```

---

### **2. Scroll-to-Top Button**

```javascript
document.querySelector('#to-top').addEventListener('click',()=>{

    let TopInterval = setInterval(()=>{
      
        let ArrowTop = document.body.scrollTop > 0 ? document.body : document.documentElement;

        if(ArrowTop.scrollTop > 0){
            ArrowTop.scrollTop = ArrowTop.scrollTop - 50;
        }
        if(ArrowTop.scrollTop < 1){
            clearInterval(TopInterval)
        }
    },10)
}, false);
```

**What it does:**
- Creates a smooth scrolling animation that brings user back to the top of the page
- The arrow button appears when user scrolls down the page

**Step-by-step breakdown:**
1. `document.querySelector('#to-top')`: Selects the button with ID 'to-top' (the arrow button at bottom-right)
2. `.addEventListener('click',()=>{})`: Waits for user to click the button
3. `let TopInterval = setInterval(()=>{...},10)`: Creates a smooth animation loop that runs every 10 milliseconds
4. `let ArrowTop = document.body.scrollTop > 0 ? document.body : document.documentElement`: Uses a ternary operator to check which scroll property to use
   - For most browsers: uses `document.documentElement.scrollTop`
   - For older browsers: uses `document.body.scrollTop`
5. `if(ArrowTop.scrollTop > 0){ ArrowTop.scrollTop = ArrowTop.scrollTop - 50; }`: Reduces scroll position by 50 pixels in each iteration, creating a smooth upward movement
6. `if(ArrowTop.scrollTop < 1){ clearInterval(TopInterval) }`: Stops the animation when page reaches the top

---

### **3. Show/Hide Scroll-to-Top Button**

```javascript
function showscroll(){
    let TopButton = document.getElementById('to-top');
    if(document.body.scrollTop > 100 || document.documentElement.scrollTop > 100){
        TopButton.classList.add('show')
    }else{
        TopButton.classList.remove('show')
    }
}

window.onscroll = () =>{
    showscroll();
}
```

**What it does:**
- Shows the scroll-to-top button only when user scrolls more than 100 pixels down
- Hides the button when user is near the top of the page

**How it works:**
1. `function showscroll(){}`: Defines a function to check scroll position
2. `if(document.body.scrollTop > 100 || document.documentElement.scrollTop > 100)`: Checks if page is scrolled more than 100 pixels
3. `TopButton.classList.add('show')`: Adds CSS class to display the button
4. `TopButton.classList.remove('show')`: Removes the class to hide the button
5. `window.onscroll = () =>{ showscroll(); }`: Runs this function every time user scrolls

---

### **4. Mobile Menu Toggle**

```javascript
const menuBtn = document.getElementById('menu_btn')
const navLinks = document.getElementById('nav_links')
const menuIcon = document.querySelector('i');

menuBtn.addEventListener('click',(e)=>{
    navLinks.classList.toggle('open')

    const isOpen = navLinks.classList.contains('open')
    menuIcon.setAttribute('class', isOpen ? 'ri-close-line' : 'ri-menu-line')
})
```

**What it does:**
- Toggles the mobile menu open/closed when user clicks the hamburger menu icon
- Changes the icon from menu icon (☰) to close icon (✕) based on menu state

**Detailed explanation:**
1. `const menuBtn = document.getElementById('menu_btn')`: Gets the hamburger menu button
2. `const navLinks = document.getElementById('nav_links')`: Gets the navigation menu
3. `const menuIcon = document.querySelector('i')`: Gets the icon element
4. `menuBtn.addEventListener('click',(e)=>{})`: Listens for clicks on the menu button
5. `navLinks.classList.toggle('open')`: Toggles the 'open' class on the menu
   - If class exists: removes it (closes menu)
   - If class doesn't exist: adds it (opens menu)
6. `const isOpen = navLinks.classList.contains('open')`: Checks if menu is now open
7. `menuIcon.setAttribute('class', isOpen ? 'ri-close-line' : 'ri-menu-line')`: Changes the icon
   - If menu is open: shows close icon (`ri-close-line`)
   - If menu is closed: shows menu icon (`ri-menu-line`)

**Ternary Operator Explanation:**
```javascript
condition ? valueIfTrue : valueIfFalse
```
This is shorthand for:
```javascript
if(condition){
    valueIfTrue
}else{
    valueIfFalse
}
```

---

## 🚀 How to Use

### **For Users:**

1. **Open the Website**
   - Double-click `index.html` or open it in your browser

2. **Navigate**
   - Scroll smoothly or click navigation links (HOME, SERVICES, ABOUT, CONTACT)
   - Use hamburger menu (☰) on mobile devices

3. **Interact**
   - Click "Explore More" buttons for more information
   - Click the arrow button (↑) to quickly return to top when scrolled down
   - Click social media icons in footer

### **For Developers:**

1. **Customize Content**
   - Edit text and images in `index.html`
   - Replace images in the `img/` folder

2. **Modify Styling**
   - Edit colors, fonts, sizes in `style.css`
   - Current color scheme uses black (#1A1110), white (#fff), and orangered

3. **Add Features**
   - Add new JavaScript functions in `index.js`
   - Example: form validation, animations, API integration

4. **Update Navigation**
   - Add new sections in HTML with unique IDs
   - Add navigation links pointing to these IDs

---

## 📱 Responsive Breakpoints

The website uses CSS media queries for responsive design:
- **Desktop**: Full layout with horizontal navigation
- **Tablet**: Adjusted spacing and font sizes
- **Mobile**: Hamburger menu, stacked layouts, optimized touch targets

---

## 🎨 Color Scheme

- **Primary Background**: `#1A1110` (Dark Brown-Black)
- **Accent Color**: `orangered` (Orange-Red buttons and highlights)
- **Text Color**: `#fff` (White)
- **Hover Effect**: Orange underline on navigation links

---

## 📄 License

This project is created by Anna Coding Corner. All rights reserved © 2026.

---

## 🤝 Contributing

To contribute to this project:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

---

## 📧 Contact

For questions or suggestions about this project, please contact:
- Email: [your-email@example.com]
- Website: [your-website.com]

---

## 📚 Additional Resources

- [MDN Web Docs - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- [CSS Tricks - Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [Remix Icon Library](https://remixicon.com/)
- [Google Fonts](https://fonts.google.com/)

---

**Happy Coding! 🚀**
