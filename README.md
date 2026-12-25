# Habakeeat — Spice Store

**A bilingual (EN / AR) storefront for a Syrian spice store in Drikeish, Tartous.**

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-19-61dafb?logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38bdf8?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)

🌐 **Live Demo:** [kingslayer3x.github.io/fine-spices-store](https://kingslayer3x.github.io/fine-spices-store/)

![Habakeeat home page](docs/preview.jpg)

## About

This is a Next.js website for **Habakeeat**, a Syrian spice store based in Drikeish, Tartous. The site presents handcrafted spice blends, pure single spices, traditional recipe ideas, and brand information in a polished storefront layout.

## Main Features

- Responsive landing page with a hero section, product sections, recipes, about section, and footer
- English and Arabic language switching with left-to-right and right-to-left layout support
- Light and dark theme switching
- Animated sections and hover effects using Framer Motion
- WhatsApp links for ordering and recipe requests
- Product image assets for spice blends, pure spices, and recipe cards

## Tech Stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 16 |
| UI | React 19 + Radix UI components |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Animation | Framer Motion |
| Icons | Lucide React |

## Getting Started

```bash
# Install dependencies
npm install

# Run the development server
npm run dev

# Build for production
npm run build

# Start the production server
npm run start

# Lint the project
npm run lint
```

## Project Structure

```text
app/          # Main Next.js pages and layout
components/   # Storefront sections and reusable UI components
lib/          # Shared utilities and context providers (language, theme)
public/       # Images, icons, and placeholder assets
styles/       # Global styling
```

## Notes

- The project is private and currently uses local static product data inside React components. Product updates can be made by editing the arrays in the related section components.

## License

Proprietary — © 2026 Habakeeat. All rights reserved. Code and brand assets belong to Habakeeat.
