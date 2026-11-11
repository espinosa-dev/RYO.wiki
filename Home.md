# RYO Project Technical Documentation

Welcome to the official repository Wiki for the **RYO** project. This documentation covers the architecture, design system, component behavior, SEO strategy, and installation instructions for the platform.
---

## Table of Contents

1. [Overview](#1-overview)
2. [Project Architecture](#2-project-architecture)
3. [Design System and Theme Variables](#3-design-system-and-theme-variables)
4. [Component Specifications](#4-component-specifications)
   - [Sidebar Navigation (Aside)](#a-sidebar-navigation-aside)
   - [Centered Authentication Card](#b-centered-authentication-card)
5. [SEO and Accessibility (A11y)](#5-seo-and-accessibility-a11y)
6. [Local Setup and Deployment](#6-local-setup-and-deployment)

---

## 1. Overview

**RYO** is a lightweight, responsive management application featuring a frosted glass user interface (Glassmorphism). Built with vanilla HTML5, CSS3, and modern JavaScript (ES6+), RYO prioritizes native web performance, accessibility, and clean visual design derived from the official RYO brand identity.

### Key Features:
- **Glassmorphic UI**: Translucent panels with background blur effects using native CSS backdrop filters.
- **Collapsible Sidebar**: Dynamic navigation drawer that shrinks to an icon-only view for optimized workspace area.
- **Centered Auth Layout**: Accessible login component centered within the main viewport.
- **Zero Third-Party Dependencies**: Pure HTML/CSS/JS stack ensuring minimal load times and easy maintenance.
- **SEO & A11y Ready**: Fully semantic markup, complete meta tags, Open Graph cards, and full keyboard accessibility.

---

## 2. Project Architecture

The directory layout of the repository is structured as follows:

```text
RYO/
├── css/
│   └── style.css          # Global resets, design variables, layouts, and glassmorphism styling
├── js/
│   └── buttons.js         # Interactive DOM logic (sidebar toggle and form interactions)
├── img/
│   └── logo.png           # Official RYO logo asset
├── index.html             # Main document with semantic layout and SEO metadata
└── README.md              # Repository overview
```

---

## 3. Design System and Theme Variables

The color palette and surface properties are defined at the root level in `css/style.css`. Colors reflect the primary blue gradient of the RYO logo balanced against neutral dark typography and frosted glass overlays.

```css
:root {
    /* Glassmorphic Surfaces */
    --bg-color: #e6e8eb;
    --bg-color2: rgba(255, 255, 255, 0.4);
    --border-color: rgba(255, 255, 255, 0.5);
    --border-glass: rgba(255, 255, 255, 0.4);
    
    /* RYO Brand Colors */
    --logo-blue: #0076ff;
    --logo-blue-gradient: linear-gradient(135deg, #00d2ff 0%, #004cff 100%);
    --logo-dark-blue: #001f3f;
    --text-primary: #1e1e24;
    --text-secondary: #5e6472;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
}

body {
    background: radial-gradient(circle at top right, #f0f4f8, #d7dde4);
    display: flex;
    min-height: 100vh;
    overflow: hidden;
}
```

---

## 4. Component Specifications

### A. Sidebar Navigation (`<aside>`)

The navigation menu provides quick routing across platform features (Home, Incidents, Chat). It operates in two layout modes: expanded and compact icon-only mode.

#### Markup Structure:
```html
<aside id="navBar">
    <div>
        <img src="./img/logo.png" alt="RYO Logo" />
    </div>
    <ul>
        <li class="active">
            <a href="#home">
                <span class="material-symbols-rounded">home</span>
                <span class="nav-text">Home</span>
            </a>
        </li>
        <li>
            <a href="#incidents">
                <span class="material-symbols-rounded">right_panel_close</span>
                <span class="nav-text">Incidents</span>
            </a>
        </li>
        <li>
            <a href="#chat">
                <span class="material-symbols-rounded">chat</span>
                <span class="nav-text">Chat</span>
            </a>
        </li>
    </ul>
    <div>
        <button id="arrowAsideButton" aria-label="Toggle Navigation Panel">
            <span class="material-symbols-rounded">right_panel_close</span>
        </button>
        <button id="exitPlatformButton" aria-label="Sign Out">
            <span class="material-symbols-rounded">logout</span>
        </button>
    </div>
</aside>
```

#### State Management (`js/buttons.js`):
The toggle logic uses `Element.classList` to switch between full and compact modes:

```javascript
const logoutButton = document.getElementById("arrowAsideButton");
const aside = document.getElementById("navBar");

logoutButton.addEventListener("click", () => {
    if (aside.classList.contains("hidden")) {
        logoutButton.innerHTML = `<span class="material-symbols-rounded">right_panel_close</span>`;
        aside.classList.remove("hidden");
    } else {
        logoutButton.innerHTML = `<span class="material-symbols-rounded">left_panel_close</span>`;
        aside.classList.add("hidden");
    }
});
```

#### Compact Mode Styling (`css/style.css`):
```css
/* Compact mode hides text and centers square icon buttons */
aside.hidden {
    width: 80px;
    padding: 24px 12px;
}

aside.hidden .nav-text {
    display: none;
}

aside.hidden ul li {
    padding: 0;
    width: 48px;
    height: 48px;
    margin: 12px auto;
    display: flex;
    align-items: center;
    justify-content: center;
}
```

---

### B. Centered Authentication Card

The main view (`<main>`) hosts the primary login component aligned centrally using Flexbox.

#### Markup Structure:
```html
<main class="login-container">
    <section class="login-card">
        <h1>Sign In</h1>
        <p class="subtitle">Welcome back to RYO</p>

        <form id="loginForm">
            <div class="input-group">
                <label for="email">Email Address</label>
                <input 
                    type="email" 
                    id="email" 
                    name="email" 
                    placeholder="name@example.com" 
                    autocomplete="email" 
                    required 
                />
            </div>

            <div class="input-group">
                <label for="password">Password</label>
                <input 
                    type="password" 
                    id="password" 
                    name="password" 
                    placeholder="••••••••" 
                    autocomplete="current-password" 
                    required 
                />
            </div>

            <div class="form-actions">
                <a href="#forgot" class="forgot-link">Forgot password?</a>
            </div>

            <button type="submit" class="submit-btn">Sign In</button>
        </form>
    </section>
</main>
```

---

## 5. SEO and Accessibility (A11y)

The application enforces search engine optimization and accessibility standards:

1. **Heading Hierarchy**: Exactly one `<h1>` per view to signal primary page intent to search engine crawlers.
2. **Explicit Labeling**: Every input has an associated `<label for="...">` element and standard `autocomplete` metadata (`email`, `current-password`).
3. **Open Graph Integration**: Includes social preview metadata in `<head>` for platform sharing (LinkedIn, X, Slack, WhatsApp).
4. **Keyboard Accessibility**: Custom icon-only buttons include descriptive `aria-label` tags.

```html
<!-- Head SEO Sample -->
<title>Sign In | RYO Management Platform</title>
<meta name="description" content="Secure login portal for RYO. Access your management dashboard, incidents, and communication tools." />
<meta property="og:title" content="Sign In | RYO Platform" />
<meta property="og:description" content="Access your RYO workspace." />
<meta property="og:type" content="website" />
<meta property="og:image" content="./img/logo.png" />
```

---

## 6. Local Setup and Deployment

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/your-username/RYO.git
   ```

2. **Navigate into the project**:
   ```bash
   cd RYO
   ```

3. **Run Locally**:
   Open `index.html` directly in any standard browser, or serve using a static web server (such as VS Code Live Server or Python `http.server`).

---
## MIT License
This project is licensed under the MIT License. It is free and open-source software, granting developers full freedom to use, modify, and distribute the code.

### Permitted Actions (What You CAN Do)
- Commercial Use: Use the project and source code in commercial applications without paying royalties.

- Modification: Modify, adapt, or transform the codebase to fit specific requirements.

- Distribution: Redistribute original or modified versions of the software.

- Private Use: Use and modify the software privately without obligation to release changes publicly.

- Sublicensing: Grant third parties sublicenses to derivative work under your own terms.

### Restrictions and Limitations (What You CANNOT Do)
- No Warranty (As-Is): Hold authors or copyright holders liable for bugs, errors, damages, or legal issues arising from software usage.

- Do Not Remove Copyright Notice: Distribute code without retaining the original copyright notice and license text.

### Mandatory Requirement
The only requirement for using or distributing this codebase is **including a copy of the original copyright notice and MIT License text in all copies or substantial portions of the software**.

---
*Documentation maintained by the RYO team. - Latest update 11/11/2026 - 20:25*