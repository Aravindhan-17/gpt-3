# GPT-3 OpenAI Landing Page

A modern, fully responsive landing page implementation for GPT-3 OpenAI, built with React 19, TypeScript, and Vite. This project demonstrates high-quality UI/UX implementation using modern web standards, CSS variables for theming, and BEM methodology for organized styling.

## � Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Design System](#design-system)
- [Components & Containers](#components--containers)

## 🔭 Overview

This project is a pixel-perfect React implementation of a modern UI design. It features complex gradients, responsive layouts, and a component-based architecture. The goal was to build a robust, type-safe application that scales well across different device sizes.

## ✨ Features

- **Modern UI/UX**: Implements glassmorphism, gradient text, and vibrant color palettes.
- **Fully Responsive**: Optimized for Mobile, Tablet, and Desktop (custom media queries).
- **Component-Based Architecture**: Modular design separating UI components from layout containers.
- **Type Safety**: Built with TypeScript to ensure predictable code behavior.
- **Clean Code**: Follows BEM naming conventions for CSS and functional programming patterns in React.

## 🛠️ Tech Stack

- **Core**: [React 19](https://react.dev/), [TypeScript](https://www.typescriptlang.org/)
- **Build Tool**: [Vite](https://vitejs.dev/)
- **Styling**: Vanilla CSS3 (BEM), CSS Variables, Flexbox, CSS Grid
- **Linting**: ESLint

## 📂 Project Structure

```text
src/
├── assets/          # Static assets (images, logos)
├── components/      # Reusable UI components
│   ├── article/     # Blog article card
│   ├── brand/       # Partner brand logos
│   ├── cta/         # Call to Action section
│   ├── feature/     # Reusable feature item with title bar
│   └── nav-bar/     # Responsive navigation
├── containers/      # Main page sections
│   ├── blog/        # Blog grid section
│   ├── features/    # Features list section
│   ├── footer/      # Site footer
│   ├── header/      # Hero section
│   ├── possibility/ # "Possibility" feature highlight
│   └── what-gpt-3/  # Explainer section
├── App.tsx          # Main entry component
├── App.css          # Global application styles
└── index.css        # CSS variables and resets
```

## � Getting Started

### Prerequisites

- Node.js (Latest LTS recommended)
- npm or yarn

### Installation

1.  **Clone the repository**

    ```bash
    git clone https://github.com/Aravindhan-17/gpt-3.git
    cd gpt-3
    ```

2.  **Install dependencies**

    ```bash
    npm install
    ```

3.  **Run Development Server**

    ```bash
    npm run dev
    ```

4.  **Build for Production**
    ```bash
    npm run build
    ```

## 🎨 Design System

### Typography

- **Font Family**: 'Manrope', sans-serif
- **Weights**: 200, 300, 400, 500, 600, 700, 800

### Color Palette

The application uses a dark theme with vibrant gradients defined in `index.css`:

- **Background**: `#040C18` (Deep Blue)
- **Footer Background**: `#031B34`
- **Text Color**: `#81AFDD` (Soft Blue)
- **Subtext**: `#FF8A71` (Salmon)
- **Gradient Bar**: `linear-gradient(103.22deg, #AE67FA -13.86%, #F49867 99.55%)`
- **Gradient Text**: `linear-gradient(89.97deg, #AE67FA 1.84%, #F49867 102.67%)`

## 🧩 Components & Containers

### Key Components

- **NavBar**: A responsive navigation bar that switches to a hamburger menu on smaller screens using React state for toggling.
- **Feature**: A highly reusable component used in both `WhatGPT3` and `Features` containers. It accepts `title` and `text` props to render content dynamically.
- **CTA**: A visually distinct "Call to Action" component designed to grab user attention.

### Key Containers

- **Header**: The hero section featuring a split layout (text/input vs. image) and overlapping elements.
- **WhatGPT3**: A grid-based layout using the `Feature` component to explain the product.
- **Blog**: A complex layout combining a featured article (large) with a grid of smaller articles.

---

_Verified Build Status: Passing_
