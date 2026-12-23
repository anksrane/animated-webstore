# Animated Webstore – Interactive 3D & Animation Experience

An interactive web experience built with React.js, Three.js and GSAP, showcasing immersive 3D visuals, scroll-driven animations and modern frontend motion design.

## 📌 Project Overview

Animated Webstore is a frontend animation showcase created to explore and demonstrate advanced web animation techniques using Three.js and GSAP.

The project combines interactive 3D elements, animated text transitions, scroll-based transformations and visually engaging sections to create a dynamic browsing experience.

It focuses on exploring the possibilities of modern frontend technologies to build immersive, interactive and visually rich web interfaces.

## 🚀 Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Component-based frontend development |
| JavaScript (ES6+) | Application logic and interactivity |
| Three.js | 3D graphics and interactive visual elements |
| GSAP | Advanced animations and motion effects |
| CSS3 | Custom styling and visual effects |
| Vite | Development server and build tooling |
| ESLint | Code quality and consistency |

## ✨ Key Features

- Interactive 3D elements using Three.js.
- Scroll-driven 3D object rotation and transformations.
- Advanced animations and transitions using GSAP.
- Animated text and word-flow effects.
- Custom loading screen with video animation.
- Interactive and visually engaging content sections.
- Reusable React components and custom hooks.
- Responsive frontend experience.

## 🌐 Live Demo

**Visit Website:** [Animated Webstore](https://animated-webstore.vercel.app/)

## 📂 Project Structure

```text
animated-webstore/
├── public/
│   ├── video/
│   │   └── loader-video.mp4
│   └── vite.svg
├── src/
│   ├── assets/
│   │   └── react.svg
│   ├── components/
│   │   ├── plus3D/
│   │   │   ├── Plus3D.css
│   │   │   ├── PlusMesh.jsx
│   │   │   ├── PlusScene.jsx
│   │   │   └── useScrollRotate.js
│   │   ├── PlusBackgroundSection/
│   │   │   ├── PlusBackgroundSection.css
│   │   │   └── PlusBackgroundSection.jsx
│   │   ├── WordsFlow/
│   │   │   ├── WordsFlow.css
│   │   │   └── WordsFlow.jsx
│   │   ├── Hero.css
│   │   ├── Hero.jsx
│   │   ├── InteractiveSection.css
│   │   ├── InteractiveSection.jsx
│   │   ├── MainLoading.css
│   │   └── MainLoading.jsx
│   ├── hooks/
│   │   ├── useGsapWordsFlow.js
│   │   └── useGsapWordsFlow copy.js
│   ├── App.css
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── .gitignore
├── eslint.config.js
├── index.html
├── package.json
└── vite.config.js
```

## ⚙️ Getting Started

Follow these instructions to run the project locally.

### Prerequisites

- Node.js (LTS recommended)
- npm

### 1. Clone the repository

```bash
git clone https://github.com/anksrane/animated-webstore.git
```

### 2. Navigate to the project directory

```bash
cd animated-webstore
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

The application will be available at the local URL provided by Vite, typically:

```text
http://localhost:5173
```

### 5. Create a production build

```bash
npm run build
```

### 6. Preview the production build

```bash
npm run preview
```

## 🧹 Code Quality

Run ESLint to check the project for code quality issues:

```bash
npm run lint
```

## 🛠️ Future Improvements

- Optimize 3D rendering and animation performance.
- Improve responsiveness across different screen sizes.
- Enhance accessibility and reduced-motion support.
- Further optimize loading and animation experiences.
- Explore additional interactive 3D experiences.

## 👨‍💻 Author

**Ankit Rane**

Frontend Developer | React.js | UI Engineer

- GitHub: [@anksrane](https://github.com/anksrane)
- Portfolio: [Personal Portfolio](https://ankit-rane-900.vercel.app/)

---

⭐ If you find this project interesting, feel free to explore the repository and share your feedback.