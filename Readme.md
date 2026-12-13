<div align="center">

<img src="assets/hero.svg" width="100%" alt="Frontend Web Development" />

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111111)

**Welcome!** This repository is a practical learning hub for frontend development, from writing semantic HTML to building responsive interfaces with modern CSS frameworks.

</div>

## 🧭 Quick Navigation

| Learn | Explore | Build & Improve |
|:---:|:---:|:---:|
| [HTML5](#html) · [CSS3](#css) | [Bootstrap](#bootstrap) · [Tailwind](#tailwind) | [Responsive Design](#responsive) · [Projects](#projects) |
| [Technology Stack](#stack) | [UI Components](#ui) · [Accessibility](#a11y) | [Roadmap](#roadmap) · [Resources](#resources) |

<img src="assets/divider.svg" width="100%" alt="" />

## 📌 About Frontend Development

Frontend development is the process of creating the visual and interactive parts of websites and web applications.

This repository focuses on learning and understanding essential frontend technologies:

- **HTML5** – Website structure and semantic elements.
- **CSS3** – Styling, layouts, animations, and responsive design.
- **Bootstrap 5** – Ready-to-use components and responsive utilities.
- **Tailwind CSS** – Utility-first styling and custom UI development.
- **JavaScript** – Website functionality and user interactions.

The main objective is to understand how these technologies work together to create modern, responsive, accessible, and user-friendly websites.

## ✨ Key Features

| | |
|---|---|
| Semantic HTML5 structure | Modern CSS styling and layouts |
| Responsive and mobile-first design | Flexbox and CSS Grid |
| Bootstrap components and utilities | Tailwind CSS utility classes |
| Reusable UI components | Interactive hover effects and animations |
| Accessible forms and navigation | Clean and maintainable code |
| Performance and SEO fundamentals | |

<a id="stack"></a>

## 🛠️ Technology Stack

| Technology | Main Purpose |
|---|---|
| HTML5 | Structure and content |
| CSS3 | Styling and layouts |
| Bootstrap 5 | Responsive UI components |
| Tailwind CSS | Utility-first styling |
| JavaScript | Interactivity and functionality |
| Git | Version control |
| GitHub | Code hosting |
| VS Code | Development environment |

<img src="assets/divider.svg" width="100%" alt="" />
<a id="html"></a>

## 🌐 1. HTML5 – Structure of the Web

**HTML** stands for HyperText Markup Language. It defines the structure and meaning of web content. HTML provides elements for headings, paragraphs, images, links, forms, tables, and page sections.

| Element | Purpose |
|---|---|
| `<header>` | Page or section header |
| `<nav>` | Navigation links |
| `<main>` | Main page content |
| `<section>` | Related content section |
| `<article>` | Independent content |
| `<aside>` | Supporting content |
| `<footer>` | Footer information |
| `<form>` | User input form |

<details>
<summary><b>Basic HTML structure</b> (click to open)</summary>

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Frontend Website</title>

    <meta
        name="description"
        content="A modern and responsive frontend website."
    >

    <link rel="stylesheet" href="style.css">
</head>

<body>

    <header>
        <nav>
            <a href="/">Home</a>
            <a href="/about.html">About</a>
        </nav>
    </header>

    <main>

        <section>
            <h1>Welcome to My Website</h1>
            <p>Building modern web experiences.</p>
        </section>

    </main>

    <footer>
        <p>&copy; 2026 Frontend Website</p>
    </footer>

    <script src="script.js"></script>

</body>
</html>
```

</details>

**Important concepts:** HTML elements and attributes, headings and paragraphs, links and images, lists and tables, forms and input types, semantic HTML, HTML5 media elements, SEO metadata.

<a id="css"></a>

## 🎨 2. CSS3 – Website Styling

**CSS** stands for Cascading Style Sheets. It controls how HTML elements look and behave visually: colors and backgrounds, typography and fonts, margins and padding, borders and shadows, Flexbox and Grid layouts, hover effects, animations and transitions, and responsive layouts.

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f5f5f5;
    color: #222;
}

.container {
    max-width: 1200px;
    margin: auto;
    padding: 20px;
}

.title {
    font-size: 32px;
    font-weight: bold;
    text-align: center;
}
```

**Flexbox** – one-dimensional layouts

```css
.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 20px;
}
```

**CSS Grid** – two-dimensional layouts

```css
.cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}
```

**CSS animation**

```css
.button {
    background: #2563eb;
    color: white;
    padding: 12px 24px;
    border-radius: 8px;
    transition: 0.3s ease;
}

.button:hover {
    background: #1d4ed8;
    transform: translateY(-3px);
}
```

**Responsive CSS**

```css
.container {
    width: 90%;
    margin: auto;
}

@media (max-width: 768px) {
    .container {
        width: 100%;
        padding: 15px;
    }
}
```

**Important concepts:** selectors and specificity, box model, display and position, Flexbox and Grid, pseudo classes and elements, transitions and animations, media queries, CSS variables, responsive design.

<img src="assets/divider.svg" width="100%" alt="" />
<a id="bootstrap"></a>

## 🅱️ 3. Bootstrap 5 – Responsive Framework

Bootstrap is a frontend toolkit that helps developers create responsive websites using ready-made components, layouts, and utility classes.

**Features:** responsive grid system, containers and rows, navigation bars, buttons and cards, forms and inputs, modals and dropdowns, alerts and badges, spacing utilities, responsive breakpoints.

**Installation** – add Bootstrap CSS inside the HTML `<head>`:

```html
<link
    href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css"
    rel="stylesheet"
>
```

Add the JavaScript bundle before the closing body tag when interactive components are needed:

```html
<script
    src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"
></script>
```

<details>
<summary><b>Container, grid, button and card examples</b></summary>

```html
<div class="container">
    <h1>Welcome to Bootstrap</h1>
    <p>Build responsive web layouts.</p>
</div>
```

```html
<div class="container">

    <div class="row g-4">

        <div class="col-12 col-md-6 col-lg-4">
            <div class="card p-3">
                Card One
            </div>
        </div>

        <div class="col-12 col-md-6 col-lg-4">
            <div class="card p-3">
                Card Two
            </div>
        </div>

        <div class="col-12 col-md-6 col-lg-4">
            <div class="card p-3">
                Card Three
            </div>
        </div>

    </div>

</div>
```

```html
<button class="btn btn-primary">
    Get Started
</button>
```

```html
<div class="card">

    <img
        src="product.jpg"
        class="card-img-top"
        alt="Product image"
    >

    <div class="card-body">

        <h5 class="card-title">Product Name</h5>

        <p class="card-text">
            Product description goes here.
        </p>

        <a href="#" class="btn btn-primary">
            Learn More
        </a>

    </div>

</div>
```

</details>

<a id="tailwind"></a>

## 🌊 4. Tailwind CSS – Utility-First Framework

Tailwind CSS is a utility-first CSS framework that allows developers to style HTML elements directly using predefined utility classes. It provides flexibility to create customized designs without writing separate CSS rules for every element.

**Features:** utility-first styling, responsive design classes, hover and focus variants, flexible layouts, custom colors and spacing, typography utilities, responsive breakpoints, custom design systems.

**Installation** – for a Vite-based project, install Tailwind CSS and its Vite plugin:

```bash
npm install tailwindcss @tailwindcss/vite
```

Add Tailwind to your Vite configuration and import it in your CSS:

```css
@import "tailwindcss";
```

Refer to the official documentation for the complete setup.

<details>
<summary><b>Button, card and responsive examples</b></summary>

```html
<button class="
    rounded-lg
    bg-blue-600
    px-6
    py-3
    font-semibold
    text-white
    transition
    hover:bg-blue-700
">
    Get Started
</button>
```

```html
<div class="
    max-w-sm
    rounded-xl
    bg-white
    p-6
    shadow-lg
">

    <h2 class="mb-3 text-2xl font-bold text-gray-900">
        Frontend Development
    </h2>

    <p class="mb-4 text-gray-600">
        Create modern and responsive websites.
    </p>

    <button class="
        rounded-lg
        bg-blue-600
        px-5
        py-2
        text-white
        hover:bg-blue-700
    ">
        Explore
    </button>

</div>
```

```html
<div class="
    grid
    grid-cols-1
    gap-4
    md:grid-cols-2
    lg:grid-cols-3
">
    <!-- Cards -->
</div>
```

</details>

## ⚖️ 5. Bootstrap vs Tailwind CSS

Both frameworks help developers build modern interfaces, but their styling approaches are different.

| Feature | Bootstrap | Tailwind CSS |
|---|---|---|
| Approach | Component-based toolkit | Utility-first |
| Components | Ready-made components | Build custom components |
| Styling | Predefined classes | Utility classes |
| Customization | Theme customization | Highly flexible |
| Responsive Design | Grid and utilities | Responsive variants |
| Learning | Beginner-friendly | Requires class familiarity |
| Best For | Standard UI development | Custom UI development |

```html
<!-- Bootstrap -->
<button class="btn btn-primary">
    Submit
</button>

<!-- Tailwind -->
<button class="rounded-lg bg-blue-600 px-5 py-3 text-white">
    Submit
</button>
```

> [!TIP]
> Choose the styling approach that best fits your project. Avoid using multiple frameworks for the same styling responsibilities without a clear plan.

<img src="assets/divider.svg" width="100%" alt="" />
<a id="responsive"></a>

## 📱 6. Responsive Web Design

Responsive web design ensures that websites work properly across different screen sizes and devices: mobile phones, tablets, laptops, desktop computers, and large displays.

**Mobile-first design:** start with a simple mobile layout and progressively improve it for larger screens.

```css
.container {
    width: 100%;
    padding: 15px;
}

@media (min-width: 768px) {
    .container {
        max-width: 720px;
        margin: auto;
    }
}

@media (min-width: 1024px) {
    .container {
        max-width: 1200px;
    }
}
```

**Best practices**

- Use flexible widths.
- Avoid unnecessary fixed dimensions.
- Use responsive images.
- Maintain readable typography.
- Test navigation on mobile.
- Check layouts at multiple screen sizes.

<a id="ui"></a>

## 🧩 7. UI Components & Design System

Reusable components help maintain consistent design across a website.

`Navbar` `Hero Section` `Buttons` `Cards` `Badges` `Forms` `Dropdowns` `Modals` `Alerts` `Pricing Sections` `Footer`

```html
<article class="card">

    <div class="card-content">

        <span class="badge">New</span>

        <h2>Product Name</h2>

        <p>
            A clean and professional product description.
        </p>

        <a href="#" class="button">
            Learn More
        </a>

    </div>

</article>
```

**Design system essentials:** primary and secondary colors, typography hierarchy, consistent spacing, border radius, shadows, button styles, responsive breakpoints.

<a id="a11y"></a>

## ♿ 8. Accessibility

Accessible websites are easier to use for people with different abilities and interaction needs.

- Use semantic HTML elements.
- Add meaningful image alt text.
- Provide labels for form fields.
- Maintain sufficient color contrast.
- Support keyboard navigation.
- Keep visible focus indicators.
- Use descriptive link text.

```html
<form>

    <label for="email">
        Email Address
    </label>

    <input
        type="email"
        id="email"
        name="email"
        autocomplete="email"
        required
    >

    <button type="submit">
        Submit
    </button>

</form>
```

## ⚡ 9. Website Performance & SEO

A professional frontend website should focus on performance, search visibility, and user experience.

**Performance optimization**

- Compress images.
- Use WebP or AVIF where appropriate.
- Minimize unnecessary CSS.
- Remove unused assets.
- Use lazy loading for non-critical images.
- Avoid unnecessary JavaScript.
- Optimize font loading.

**SEO fundamentals** – use meaningful page titles, a meta description, and descriptive headings and links.

```html
<title>Professional Frontend Website</title>

<meta
    name="description"
    content="Explore modern frontend development using HTML, CSS, Bootstrap and Tailwind CSS."
>
```

## 🏗️ 10. Recommended Project Structure

A well-organized frontend project is easier to maintain and expand.

```text
frontend-project/
│
├── index.html
│
├── pages/
│   ├── about.html
│   ├── services.html
│   └── contact.html
│
├── css/
│   ├── reset.css
│   ├── variables.css
│   ├── style.css
│   ├── components.css
│   └── responsive.css
│
├── js/
│   └── main.js
│
├── assets/
│   ├── images/
│   ├── icons/
│   ├── fonts/
│   └── videos/
│
├── .gitignore
└── README.md
```

The structure can be adapted depending on whether the project uses plain HTML, Bootstrap, Tailwind, or a build tool such as Vite.

<img src="assets/divider.svg" width="100%" alt="" />

## 🚀 11. Getting Started

Install Visual Studio Code, Google Chrome or another modern browser, Git, and Node.js with npm (for build-tool workflows).

```bash
# Check your installations
node --version
npm --version
git --version

# Clone, open the folder, open VS Code
git clone <YOUR_REPOSITORY_URL>
cd <PROJECT_FOLDER>
code .
```

For a basic HTML and CSS project, open `index.html` in your browser or use a local development server. For projects using Tailwind or other build tools, follow the relevant setup and development commands.

## 🧪 12. Development Workflow

```mermaid
flowchart LR
    A[Understand requirements] --> B[Plan page structure] --> C[Write HTML] --> D[Design with CSS]
    D --> E[Add Bootstrap / Tailwind] --> F[Add JavaScript] --> G[Make responsive]
    G --> H[Check accessibility] --> I[Optimize performance] --> J[Test] --> K[Deploy]
```

## 🌿 13. Git & GitHub Workflow

Git helps track changes and GitHub makes it easier to manage and share your projects.

```bash
git init                      # Initialize Git
git status                    # Check changes
git add .                     # Add files
git commit -m "Add frontend development files"
git remote add origin <YOUR_REPOSITORY_URL>
git push -u origin main       # Push to GitHub
```

**Recommended commit messages**

```text
feat: add responsive navbar
fix: correct mobile layout
style: improve website design
docs: update README
refactor: organize project files
perf: optimize website images
```

## 🧹 14. Code Quality Checklist

**HTML**
- [ ] Semantic elements are used correctly.
- [ ] Images have appropriate alt attributes.
- [ ] Forms include labels.
- [ ] Headings follow a logical hierarchy.
- [ ] Links have meaningful descriptions.

**CSS**
- [ ] Consistent naming conventions.
- [ ] Reusable styling.
- [ ] Responsive layouts.
- [ ] Consistent spacing and typography.
- [ ] Hover and focus states.
- [ ] No unnecessary duplicate rules.

**Bootstrap & Tailwind**
- [ ] Framework classes are used correctly.
- [ ] Responsive utilities are tested.
- [ ] Custom styling is organized.
- [ ] Dependencies are configured correctly.
- [ ] Production builds are tested.

**Final review**
- [ ] Test on desktop and mobile.
- [ ] Check browser compatibility.
- [ ] Optimize images and assets.
- [ ] Verify navigation and forms.
- [ ] Update project documentation.

<img src="assets/divider.svg" width="100%" alt="" />
<a id="roadmap"></a>

## 🗺️ 15. Frontend Development Roadmap

```mermaid
flowchart TD
    A[HTML fundamentals] --> B[CSS basics] --> C[Flexbox and Grid] --> D[Responsive design]
    D --> E[Bootstrap 5] --> F[Tailwind CSS] --> G[JavaScript basics] --> H[DOM and events]
    H --> I[APIs and Fetch] --> J[React.js] --> K[Real-world projects] --> L[Advanced frontend]
```

<a id="projects"></a>

## 💡 16. Practice Projects

| No. | Project | Technologies |
|:---:|---|---|
| 01 | Personal Portfolio | HTML, CSS |
| 02 | Responsive Landing Page | HTML, CSS |
| 03 | Product Cards | CSS, Bootstrap |
| 04 | Login & Registration Page | HTML, CSS |
| 05 | Admin Dashboard | Bootstrap |
| 06 | Responsive Website | Tailwind CSS |
| 07 | Quiz Application | HTML, CSS, JS |
| 08 | Weather Application | HTML, CSS, JS, API |
| 09 | E-commerce UI | HTML, CSS, JavaScript |
| 10 | React Website | React.js |

<a id="resources"></a>

## 📚 17. Learning Resources

| Resource | Documentation |
|---|---|
| HTML | [MDN HTML](https://developer.mozilla.org/en-US/docs/Web/HTML) |
| CSS | [MDN CSS](https://developer.mozilla.org/en-US/docs/Web/CSS) |
| JavaScript | [MDN JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) |
| Bootstrap | [Bootstrap Docs](https://getbootstrap.com/docs/) |
| Tailwind CSS | [Tailwind Docs](https://tailwindcss.com/docs) |
| Git | [Git Documentation](https://git-scm.com/doc) |
| GitHub | [GitHub Docs](https://docs.github.com) |

## 🤝 18. Best Practices

- Write clean and readable code.
- Use semantic HTML.
- Follow consistent CSS naming conventions.
- Build mobile-first layouts.
- Use reusable components.
- Avoid unnecessary dependencies.
- Maintain accessible interfaces.
- Optimize images and assets.
- Keep project folders organized.
- Test before deployment.
- Update documentation regularly.

## 🔮 19. Future Learning Goals

- Improve advanced CSS skills.
- Master JavaScript fundamentals.
- Build interactive web applications.
- Learn React.js and component architecture.
- Understand API integration.
- Develop reusable UI components.
- Improve responsive design skills.
- Build real-world frontend projects.
- Learn modern development workflows.

<img src="assets/divider.svg" width="100%" alt="" />

<div align="center">

## 👨‍💻 About the Author

**Harshit Kunjadiya**<br>
Frontend Developer | Web Development Learner

<a href="https://github.com/harshit-kunjadiya-07"><img src="https://img.shields.io/badge/GitHub-Follow_Me-181717?style=for-the-badge&logo=github&logoColor=white" alt="Follow on GitHub" /></a>

### ⭐ Support

If you find this learning resource useful, give the repository a ⭐ star, share it with other developers, explore the examples, and suggest improvements.

**🚀 Learn • Design • Develop • Improve**<br>
Build clean. Think responsive. Create better web experiences.

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=15&pause=1200&color=06B6D4&center=true&vCenter=true&width=500&lines=Keep+Learning;Keep+Building;Keep+Improving" alt="Animated closing message" />

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:2563EB,100:06B6D4&height=130&section=footer" alt="" />

</div>
