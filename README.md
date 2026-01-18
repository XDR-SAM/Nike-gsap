<div align="center">
  
![MAKEZAA Banner](readmebanner.png)

<h1 align="center">Nike Air Max Showcase</h1>

<p align="center">
  <strong>An Animated UI/UX Experience</strong>
</p>

<p align="center">
  Crafted by <strong>Sami</strong> • MAKEZAA Studio Inc. • UI/UX Department
  <br/>
  <a href="https://makezaa.com"><strong>makezaa.com</strong></a>
</p>

<br/>

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Made with](https://img.shields.io/badge/made%20with-TailwindCSS-38B2AC)](#)
[![Animation](https://img.shields.io/badge/animation-GSAP-yellow)](#)
[![Smooth Scroll](https://img.shields.io/badge/scroll-Lenis-purple)](#)

</div>

---

## 🎨 Project Overview

An immersive **Nike Air Max showcase interface** demonstrating cutting-edge UI/UX principles with fluid animations, smooth scrolling, and premium interactions. This project exemplifies modern web design standards and showcases the power of motion design in digital experiences.

### Key Features
- **Fluid Animations** powered by GSAP
- **Smooth Scrolling** with Lenis integration  
- **Responsive Design** for all devices
- **Interactive Product Gallery** with modal transitions
- **Shopping Cart System** with visual feedback
- **Premium Dark Theme** aesthetic

---

## 🚀 Technical Stack

| Technology | Purpose |
|------------|---------|
| **HTML5** | Semantic markup structure |
| **TailwindCSS** | Utility-first styling framework |
| **GSAP 3.12+** | Professional animation engine |
| **Lenis** | Smooth scrolling library |
| **JavaScript ES6+** | Interactive functionality |

### Core Libraries
```html
<script src="https://cdn.tailwindcss.com"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollToPlugin.min.js"></script>
<script src="https://unpkg.com/lenis@1.0.45/dist/lenis.min.js"></script>
```

---

## 📁 Project Structure

```
shoe website demo/
├── index.html           # Main application file
├── nike.png            # Nike brand logo
├── shoe.png            # Hero product image
├── readmebanner.png    # Project banner
└── collection/         # Product gallery images
    ├── 1.png
    ├── 2.png
    ├── 3.png
    ├── 4.png
    ├── 5.png
    └── 6.png
```

---

## ✨ Key UI/UX Features

### 🎯 **Hero Section Animation**
- Entrance animation for the featured shoe
- Continuous subtle floating effect
- Responsive typography scaling

### 🔄 **Smooth Navigation**
- Active section highlighting
- GSAP-powered scroll transitions
- Vertical sidebar navigation on desktop
- Mobile-friendly top navigation

### 🛍️ **Interactive Shopping Experience**
- **Product Gallery**: Click-to-expand modals
- **Cart System**: Add items with visual feedback
- **Checkout Flow**: Seamless purchase transition
- **Thank You Screen**: Elegant success confirmation

### 🎨 **Visual Design Elements**
- **Dark Theme**: Premium black aesthetic
- **Typography**: Custom font stack (Inter, Oswald, Anton)
- **Color Palette**: 
  - Primary: `#000000` (Brand Black)
  - Accent: `#D4AF37` (MAKEZAA Gold)
  - Secondary: `#757575` (Brand Gray)

---

## 🔧 Implementation Highlights

### Animation Sequences

#### 1. Page Load Hero Animation
```javascript
gsap.from("#hero-shoe", { 
  x: 200, 
  opacity: 0, 
  rotate: 0, 
  duration: 2, 
  ease: "power4.out" 
});

gsap.to("#hero-shoe", { 
  y: -20, 
  duration: 2, 
  yoyo: true, 
  repeat: -1, 
  ease: "sine.inOut" 
});
```

#### 2. Overlay Transitions
```javascript
// Circular reveal animation
gsap.to(el, { 
  clipPath: 'circle(150% at 50% 50%)', 
  duration: 1.2, 
  ease: "expo.inOut" 
});
```

#### 3. Purchase Flow
```javascript
gsap.timeline()
  .to(thankYouScreen, { 
    clipPath: 'circle(150% at 50% 50%)', 
    duration: 1.5, 
    ease: "power4.inOut" 
  })
  .from(contentElements, { 
    y: 100, 
    opacity: 0, 
    stagger: 0.2, 
    duration: 1, 
    ease: "power4.out" 
  });
```

### Smooth Scrolling Integration
```javascript
const lenis = new Lenis();

function raf(time) {
  lenis.raf(time);
  requestAnimationFrame(raf);
}
requestAnimationFrame(raf);
```

---

## 🎯 User Experience Flow

1. **Landing** → Hero section with animated Nike Air Max
2. **Explore** → Collection gallery with interactive cards
3. **Engage** → Product detail modals on click
4. **Shop** → Add to cart with visual feedback
5. **Checkout** → Seamless purchase flow
6. **Confirmation** → Thank you screen with brand messaging

---

## 📱 Responsive Design

### Breakpoints
- **Mobile**: `< 768px` - Vertical layout, top navigation
- **Desktop**: `≥ 768px` - Horizontal layout, sidebar navigation

### Adaptive Components
- Flexible grid layouts
- Scalable typography with `clamp()`
- Responsive image sizing
- Touch-friendly interactive elements

---

## 🏆 UI/UX Excellence

### Motion Design Principles Applied
✅ **Meaningful Transitions** - Every animation serves a purpose  
✅ **Consistent Timing** - Unified easing functions  
✅ **Visual Feedback** - Immediate response to user actions  
✅ **Progressive Disclosure** - Content revealed appropriately  
✅ **Accessibility Ready** - Semantic HTML structure  

### Performance Optimizations
- Hardware-accelerated animations
- Efficient DOM manipulation
- Optimized image assets
- Minimal JavaScript footprint

---

## 🚀 Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Internet connection (for CDN resources)

### Quick Setup
1. Clone or download the project
2. Open `index.html` in your browser
3. Experience the animated interface!

### Local Development
```bash
# Serve locally (if you have live-server installed)
npx live-server

# Or simply open in browser
open index.html
```

---

## 🎨 Customization Guide

### Changing Color Scheme
Modify the Tailwind config in `<head>`:
```javascript
colors: { 
  brandBlack: '#000000', 
  brandGray: '#757575', 
  makezaaGold: '#D4AF37' 
}
```

### Adding New Products
1. Add images to `/collection/` folder
2. Update the loop counter in the collection section:
```javascript
for (let i = 1; i <= 6; i++) // Change 6 to desired number
```

### Modifying Animations
Adjust timing values in the GSAP animations:
```javascript
duration: 2  // Controls animation speed
ease: "power4.out"  // Different easing functions
```

---

## 📊 Browser Support

| Browser | Version | Status |
|---------|---------|--------|
| Chrome | 88+ | ✅ Full support |
| Firefox | 85+ | ✅ Full support |
| Safari | 14+ | ✅ Full support |
| Edge | 88+ | ✅ Full support |

---

## 🤝 Contributing

This is a demonstration project showcasing UI/UX capabilities. While not actively maintained for contributions, feel free to:

- Fork and experiment with the animations
- Study the implementation patterns
- Use as inspiration for your projects

---

## 📄 License

This project is created by **Sami** from **MAKEZAA Studio Inc.** for demonstration purposes.

All Nike branding and imagery are property of Nike, Inc.

---

## 👨‍💻 About MAKEZAA

**MAKEZAA Studio Inc.** specializes in premium digital experiences combining:
- High-fidelity UI/UX design
- Cutting-edge frontend development
- Seamless user interactions
- Performance-optimized solutions

Visit us at [makezaa.com](https://makezaa.com) to explore our portfolio and services.

---

<div align="center">

### Built with 💛 by Sami  
**MAKEZAA UI/UX Department**

[Website](https://makezaa.com) • [LinkedIn](https://www.linkedin.com/company/makezaa) • [Facebook](https://www.facebook.com/makezaa.inc)

---

<p align="center">
  <sub>If you appreciate this work, consider starring ⭐ the repository!</sub>
</p>


</div>
