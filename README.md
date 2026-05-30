# Alex Nova — Graphic Designer Portfolio

A stunning, modern portfolio website built with **React + Vite + Tailwind CSS + Framer Motion**.

## ✨ Features

- 🌙 Dark theme with neon purple/blue/orange accents
- 💎 Glassmorphism UI throughout
- 🎯 Custom glowing cursor (desktop)
- ⚡ Framer Motion animations (scroll reveal, page transitions, hover effects)
- 📱 Fully responsive (mobile-first)
- 🎨 Portfolio grid with category filtering
- 🖼️ Project modal with full details
- 🌟 Testimonials carousel with auto-advance
- 📬 Contact form with success state
- 💬 Floating WhatsApp button
- 🌙/☀️ Dark/Light mode toggle
- 🔤 Typing effect hero tagline
- ⏳ Animated loading screen

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

Open **http://localhost:5173** in your browser.

## 📁 Project Structure

```
src/
├── components/
│   ├── ui/           # Reusable components
│   │   ├── Button.jsx
│   │   ├── CustomCursor.jsx
│   │   ├── Loader.jsx
│   │   ├── Modal.jsx
│   │   └── Navbar.jsx
│   └── sections/     # Page sections
│       ├── Hero.jsx
│       ├── About.jsx
│       ├── Portfolio.jsx
│       ├── Services.jsx
│       ├── Testimonials.jsx
│       ├── Contact.jsx
│       └── Footer.jsx
├── data/
│   └── portfolioData.js   # ✏️ Edit this to update content
├── hooks/
│   └── index.js           # Custom React hooks
├── App.jsx
├── main.jsx
└── index.css
```

## ✏️ Customization

All content lives in **`src/data/portfolioData.js`**:

- `designerInfo` — Name, bio, contact details, social links
- `skills` — Skill bars with percentage levels
- `portfolioItems` — Portfolio projects (add images by replacing gradient+icon)
- `services` — Service offerings
- `testimonials` — Client reviews

## 🖼️ Adding Real Images

Replace the emoji icons in `portfolioItems` with actual image URLs:

```js
// In portfolioData.js
{
  id: 1,
  title: "Neon Nights Festival",
  imageUrl: "/images/neon-nights.jpg",  // add this
  // ...
}
```

Then update the `PortfolioCard` component to use `<img>` instead of emoji.

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| React 18 | UI framework |
| Vite | Build tool |
| Tailwind CSS | Styling |
| Framer Motion | Animations |
| Lucide React | Icons |
| React Icons | Brand icons |
