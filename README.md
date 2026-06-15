# Acme Rockets - Tailwind CSS Tutorial Project

A comprehensive learning project demonstrating modern **Tailwind CSS** fundamentals and best practices through the creation of a professional rocket company landing page.

**Live Demo:** https://acme-rockets-dave.onrender.com/

---

## 📚 About This Project

This repository contains a hands-on tutorial project based on **Dave Gray's Tailwind CSS course**. It covers essential web development skills including:

- ✅ **Utility-First CSS Workflow** with Tailwind CSS
- ✅ **Responsive Design** with mobile-first approach
- ✅ **Modern HTML5 Structure**
- ✅ **Build Tooling** with Node.js and PostCSS
- ✅ **Code Formatting** with Prettier
- ✅ **Custom Tailwind Configuration**
- ✅ **Animation & Interactivity**
- ✅ **Production Deployment**

---

## 🎬 Tutorial Series

This project follows along with **Dave Gray's Tailwind CSS Playlist**:

📺 **Playlist:** [Dave Gray - Tailwind CSS Tutorial](https://www.youtube.com/playlist?list=PL0Zuz27SZ-6M8znNpim8dRiICRrP5HPft)

**Topics Covered:**
- Introduction to Tailwind CSS
- Setup and Installation
- Utility Classes & Responsive Design
- Custom Configuration
- Component Creation
- Animation & Effects
- Deployment Strategies

---

## 🛠️ Tech Stack

| Technology | Purpose | Version |
|---|---|---|
| **Tailwind CSS** | Utility-first CSS framework | ^3.4.17 |
| **PostCSS** | CSS transformation tool | ^8.5.15 |
| **Autoprefixer** | Vendor prefix automation | ^10.5.0 |
| **Prettier** | Code formatter | Latest |
| **Node.js** | JavaScript runtime | Latest |

---

## 📂 Project Structure

```
tailwindcss-tuts-by-dave/
├── src/
│   ├── input.css                 # Source CSS (Tailwind directives)
│   └── index.html                # Main HTML template
├── build/
│   ├── css/
│   │   └── style.css             # Compiled Tailwind CSS (generated)
│   └── index.html                # Built HTML output
├── node_modules/                 # Dependencies (ignored in git)
├── tailwind.config.js            # Tailwind configuration
├── package.json                  # Project dependencies & scripts
├── package-lock.json             # Dependency lock file
├── .gitignore                    # Git ignore rules
└── README.md                     # This file
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** (v14 or higher)
- **npm** (comes with Node.js)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Thakeeb22/tailwindcss-tuts-by-dave.git
   cd tailwindcss-tuts-by-dave
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run build
   ```
   This command:
   - Watches your `src/input.css` file
   - Processes Tailwind directives
   - Outputs compiled CSS to `build/css/style.css`
   - Auto-rebuilds on file changes

4. **Format your code (optional)**
   ```bash
   npm run prettier
   ```
   This runs Prettier with Tailwind CSS plugin to sort class names.

5. **Open in browser**
   - Open `build/index.html` in your web browser
   - Or use a live server extension (Live Server, etc.)

---

## 📋 Available Scripts

### `npm run build`
Starts Tailwind CSS build in watch mode. The compiler will:
- Monitor `src/input.css` for changes
- Process Tailwind directives (`@tailwind`, `@layer`, etc.)
- Generate optimized CSS in `build/css/style.css`
- Run continuously until stopped (Ctrl+C)

### `npm run prettier`
Formats all HTML files with Prettier and sorts Tailwind class names for consistency.

---

## ⚙️ Configuration

### Tailwind Config (`tailwind.config.js`)

This project includes custom Tailwind extensions:

**Custom Breakpoints:**
- `wide-screen` — For aspect ratios ≥ 3:2
- `tall-screen` — For aspect ratios ≤ 13:20

**Custom Animations:**
- `open-menu` — Smooth menu opening effect with scale animation (0.5s)

**Example Usage:**
```html
<!-- Responsive classes -->
<div class="wide-screen:flex tall-screen:block">
  Responsive content
</div>

<!-- Animation -->
<nav class="animate-open-menu">
  Menu content
</nav>
```

---

## 🎨 Key Features

### Responsive Design
- Mobile-first approach using Tailwind breakpoints
- Custom aspect-ratio breakpoints for flexible layouts
- Tested across all device sizes

### Animations & Interactivity
- Custom keyframe animation for menu interactions
- Smooth transitions and effects
- Performance-optimized animations

### Modern Tooling
- PostCSS for advanced CSS processing
- Autoprefixer for browser compatibility
- Prettier for consistent code formatting
- Watch mode for rapid development

---

## 📱 What You'll Learn

By completing this tutorial and project, you'll understand:

1. **Tailwind Fundamentals**
   - Utility classes vs. traditional CSS
   - Responsive design patterns
   - Component extraction

2. **Development Workflow**
   - Setting up Tailwind with build tools
   - Watch mode for efficient development
   - Code formatting best practices

3. **Web Design Principles**
   - Mobile-first responsive design
   - Color schemes and typography
   - Spacing and layout systems

4. **Modern Web Development**
   - Build automation with npm scripts
   - PostCSS and CSS preprocessing
   - Production optimization

---

## 🌍 Deployment

This project is currently deployed on **Render**:

**Live URL:** https://acme-rockets-dave.onrender.com/

### Deploying Your Own Version

**Option 1: Render (Recommended)**
1. Push your code to GitHub
2. Connect your repository to Render
3. Set build command: `npm install && npm run build`
4. Set publish directory: `build/`
5. Deploy!

**Option 2: Netlify**
1. Connect your GitHub repository
2. Build command: `npm run build`
3. Publish directory: `build/`

**Option 3: Vercel**
1. Import your GitHub repository
2. Configure with same build settings
3. Deploy automatically on push

---

## 📚 Learning Resources

- **Official Tailwind Docs:** https://tailwindcss.com/docs
- **Tutorial Playlist:** https://www.youtube.com/playlist?list=PL0Zuz27SZ-6M8znNpim8dRiICRrP5HPft
- **Tailwind UI Components:** https://tailwindui.com/
- **Dave Gray YouTube Channel:** https://www.youtube.com/@DaveGrayTeachesCode

---

## 💡 Tips for Learning

1. **Experiment with classes** — Don't just copy-paste; type out classes to learn them
2. **Check the config** — Understand what's customized in `tailwind.config.js`
3. **Use the docs** — Refer to official Tailwind docs frequently
4. **Build projects** — Apply concepts to real projects
5. **Read others' code** — Look at Tailwind-built projects for inspiration

---

## 🤝 Contributing

This is a personal learning project, but feel free to:
- Fork and create your own version
- Submit improvements via pull requests
- Share your learnings with others

---

## 📄 License

This project is licensed under the **ISC License**. See `package.json` for details.

---

## 👨‍💻 Author

**Created by:** Thakeeb22  
**Based on:** Dave Gray's Tailwind CSS Tutorial Series  
**Repository:** https://github.com/Thakeeb22/tailwindcss-tuts-by-dave

---

## 🎯 Next Steps

- ✅ Follow along with Dave's tutorial videos
- ✅ Experiment with custom Tailwind configurations
- ✅ Deploy your version to the web
- ✅ Build your own projects with Tailwind CSS
- ✅ Share your progress with the community

---

**Happy Learning! 🚀**
