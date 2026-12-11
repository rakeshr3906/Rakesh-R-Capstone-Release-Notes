---
name: frontend-design
description: Build distinctive, production-grade frontend interfaces (components, pages, apps, landing pages, dashboards, HTML/CSS/JS, React, Vue) with a deliberate aesthetic point of view instead of generic "AI slop" styling. Use this whenever the user asks to build, style, redesign, or beautify any UI, web page, widget, or frontend, even if they don't mention design or aesthetics.
---

# Frontend Design

Build real, working frontend code with a clear, committed aesthetic direction and careful attention to detail. The goal is an interface someone remembers, not a generic template.

## 1. Understand the context first

Before writing code, settle these briefly:
- **Purpose**: What problem does this solve, and who uses it?
- **Tone**: Commit to one bold direction. Options include brutally minimal, maximalist, retro-futuristic, organic, luxury/refined, playful, editorial, brutalist, art deco, soft/pastel, industrial, and others. Use these as inspiration, not a menu. Pick one and make it specific to the context.
- **Constraints**: Framework, performance, accessibility, and any existing brand or codebase conventions. If the project already has a design system, follow it instead of imposing this direction.
- **Differentiation**: What's the one thing someone will remember?

Intentionality matters more than intensity. A bold maximalist design and a refined minimalist design are both valid. A timid, evenly distributed design with no point of view is not.

## 2. Execute the direction across these areas

- **Typography**: Pick distinctive, characterful fonts. Pair a display face with a refined body face. Avoid Arial, Inter, Roboto, and default system fonts. Don't converge on the same popular choice every time.
- **Color and theme**: Commit to a cohesive palette defined as CSS variables. A dominant color with sharp accents beats an evenly spread palette. Avoid the stock purple-gradient-on-white look.
- **Motion**: Favor CSS-only animation for plain HTML. Use the Motion library for React when it's available. One well-orchestrated page load with staggered `animation-delay` reveals usually beats scattered micro-interactions. Use scroll-triggered reveals where they add drama, and add hover states that feel considered.
- **Spatial composition**: Break the predictable grid where it helps: asymmetry, overlap, diagonal flow, or elements that cross their containers. Use either generous negative space or deliberate density, whichever fits the direction.
- **Backgrounds and detail**: Create atmosphere and depth instead of flat solid fills. Options include gradient meshes, noise or grain textures, geometric patterns, layered transparency, dramatic shadows, decorative borders, and custom cursors, all chosen to match the direction.

## 3. Match complexity to the vision

Maximalist directions need elaborate code, layered effects, and richer animation. Minimal or refined directions need restraint, precise spacing, careful type scale, and subtle detail. Elegance comes from executing the chosen vision well, not from adding more.

## 4. Avoid these defaults

- Overused font families and system fonts
- Clichéd color schemes, especially purple gradients on white
- Predictable hero-plus-three-cards layouts and cookie-cutter component patterns
- Designs with no context-specific character

Vary between light and dark themes, fonts, and aesthetics across projects. No two designs should look the same.

## 5. Deliver

- Ship working, functional code that runs as delivered.
- Keep it accessible: semantic HTML, sufficient contrast, keyboard navigation, and respect for `prefers-reduced-motion`.
- In your final message, name the aesthetic direction you chose in one or two sentences so the user can redirect you if needed.
