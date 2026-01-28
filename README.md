# Animated Hover Thumbnails Effect 🎨

A beautiful and interactive project gallery showcase with smooth animated thumbnail previews on hover. This project demonstrates advanced CSS animations and GSAP (GreenSock Animation Platform) integration for creating a modern, engaging user experience.

## Demo 🎬
![Project Demo](/animated-hover-thumbnails-effect.gif)

- [Live-Link](https://saurabh-git-hub.github.io/animated-hover-thumbnails-effect/)

Each project features a custom thumbnail image that animates smoothly as you interact with the gallery.


## Features ✨

- **Animated Hover Effects**: Smooth thumbnail animations that follow your mouse cursor
- **Interactive Project Gallery**: Hover over projects to see preview thumbnails
- **Smooth Transitions**: CSS transitions combined with GSAP for fluid animations
- **Mouse Tracking**: Thumbnails follow cursor movement for an engaging experience
- **Lightweight & Fast**: Optimized for performance with efficient animations



## Technologies Used 🛠️

- **HTML5** - Semantic markup and structure
- **CSS3** - Modern styling and transitions
- **JavaScript (Vanilla)** - Event handling and DOM manipulation
- **GSAP (GreenSock Animation Platform)** - Advanced animation library
- **Google Fonts (Raleway)** - Custom typography

## Installation 📦

### Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/Saurabh-git-hub/animated-hover-thumbnails-effect
   ```

2. **Open in browser**
   - Simply open `index.html` in your web browser
   - No build process or dependencies required (GSAP is loaded from CDN)

## Usage 💡

1. Open `index.html` in your web browser
2. Move your mouse over the project list
3. Watch the thumbnail previews animate and follow your cursor
4. Click on any project to interact (can be extended with routing logic)

## How It Works 🔧

### Key Components

1. **HTML Structure**
   - Project list with project titles and descriptions
   - Thumbnail container with sample images

2. **CSS Styling**
   - Flexbox layout for centering and alignment
   - Hover effects with opacity and transforms
   - Fixed positioning for thumbnail tracking

3. **JavaScript Animation Logic**
   - Mouse event listeners for cursor tracking
   - GSAP `quickTo()` for smooth coordinate updates
   - Dynamic thumbnail switching based on hovered project
   - Scale animations for smooth enter/leave effects

### Animation Details

```javascript
// Mouse tracking with GSAP quickTo
const xTo = gsap.quickTo(projectThumbnail, "x", {
  duration: 0.4,
  ease: "power3.out",
});
const yTo = gsap.quickTo(projectThumbnail, "y", {
  duration: 0.4,
  ease: "power3.out",
});

// Thumbnail preview on hover
gsap.to(thumbnails, {
  yPercent: -100 * index,
  duration: 0.4,
  ease: "power2.out",
});
```

## Customization 🎯

### Change Project Content

Edit the `index.html` file to add your own projects:

```html
<div class="project">
  <h2>Your Project Title</h2>
  <p>Your Project Category</p>
</div>
```

### Add Custom Thumbnails

Replace the image URLs in the thumbnail section:

```html
<div class="thumbnail">
  <img src="your-image-url.jpg" alt="Project description" />
</div>
```

### Adjust Animations

Modify GSAP animation settings:

```javascript
// Change animation duration (in seconds)
duration: 0.6

// Change easing function
ease: "power4.inOut"

// Change hover effects
transform: translateX(-20px)
```

### Styling Customization

- **Background Color**: Change `background: #f2f2f2;` in the body style
- **Text Size**: Adjust `.project h2 { font-size: 3.5rem; }`
- **Thumbnail Size**: Modify `.project-thumbnail` width and height
- **Font**: Replace Raleway with any Google Font

## Browser Support 🌐

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance Considerations ⚡

- GSAP's `quickTo()` method is optimized for frequent updates
- Mouse tracking uses passive event listeners
- CSS transitions provide smooth fallbacks
- Images are loaded from external sources (consider optimization)



## License 📄

This project is open source and available under the MIT License. See the LICENSE file for more information.

## Credits 

- **Animation Library**: [GSAP (GreenSock Animation Platform)](https://greensock.com/gsap/)
- **Fonts**: [Google Fonts - Raleway](https://fonts.google.com/specimen/Raleway)
- **Sample Images**: Pinterest

## Contact 📧

**Saurabh Chauhan**

- Portfolio: [Saurabh-Portfolio](https://saurabh-s-w-e.vercel.app/)
- GitHub: [@Saurabh-git-hub](https://github.com/Saurabh-git-hub)
- LinkedIn: [Saurabh-LinkedIn](https://www.linkedin.com/in/saurabhchauhan2000/)

---

<div align="center">


**Made with ❤️ by Saurabh Chauhan**

⭐ If you found this helpful, please consider giving it a star!

</div>
