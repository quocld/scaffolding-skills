---
name: ui-ux-promax
description: Use when building or improving UI components, pages, or design systems in Next.js/React projects. Triggers on: designing product cards, hero sections, navigation, cart UI, checkout flow, landing pages, animations, responsive layouts, or any visual/UX task. Also use when output looks "generic", "bland", or "like a template".
---

# UI/UX Promax

## Overview

Ship UI that looks and feels premium. Every component should have intentional hierarchy, breathing room, motion, and delight. Generic = failure.

**Core principle:** Real stores spend millions on design. Match that bar. If it looks like a free template, redo it.

---

## The Promax Checklist

Before marking any UI task done, verify ALL of these:

### Visual Hierarchy
- [ ] One clear focal point per section (product image, CTA, headline)
- [ ] Font sizes follow a real scale (e.g., 12/14/16/20/24/32/40/56px) — no arbitrary px
- [ ] Weight contrast: at least one element bold/black per section
- [ ] Color used purposefully — not just "looks nice"

### Spacing & Layout
- [ ] Consistent spacing units (multiples of 4 or 8) — no random margins
- [ ] Content max-width set (prose: 65ch, layout: 1280px, wide: 1440px)
- [ ] Sections have generous vertical padding (py-16 minimum on desktop)
- [ ] Cards have equal internal padding — never mixed

### Typography
- [ ] Headings: tight tracking (`tracking-tight` or `-0.02em`)
- [ ] Body: comfortable line-height (`leading-relaxed` = 1.625)
- [ ] No more than 2 font families per page
- [ ] Line length capped at 70ch for readable paragraphs

### Color & Contrast
- [ ] Text contrast passes WCAG AA (4.5:1 minimum)
- [ ] Primary action color is distinct and used sparingly
- [ ] Backgrounds use subtle tones, not pure white/black
- [ ] Hover/focus states are visible and intentional

### Motion & Interaction
- [ ] Hover states on all clickable elements
- [ ] Transitions: 150–300ms, ease-out (never linear)
- [ ] Page-level animations use `framer-motion` with stagger
- [ ] Loading states exist (skeleton, spinner, or shimmer)
- [ ] No layout shift on load

### Responsive
- [ ] Mobile-first: design for 375px, then scale up
- [ ] Touch targets: minimum 44x44px
- [ ] Grid collapses gracefully (4col → 2col → 1col)
- [ ] Images never overflow or distort

### E-commerce Specific
- [ ] Price is always visually prominent
- [ ] "Add to Cart" CTA is above the fold on product page
- [ ] Out-of-stock state handled visually
- [ ] Product images: consistent aspect ratio (4:5 or 1:1)
- [ ] Cart count badge visible in nav at all times

---

## Component Patterns

### Product Card — Gold Standard

```tsx
// aspect-[4/5] image, price prominent, hover lifts card
<div className="group relative overflow-hidden rounded-2xl bg-neutral-50">
  <div className="aspect-[4/5] overflow-hidden">
    <img
      className="h-full w-full object-cover transition-transform duration-500 group-hover:scale-105"
      src={image} alt={title}
    />
  </div>
  {/* Quick add — appears on hover */}
  <div className="absolute bottom-0 left-0 right-0 translate-y-full transition-transform duration-300 group-hover:translate-y-0">
    <button className="w-full bg-black py-3 text-sm font-medium text-white">
      Quick Add
    </button>
  </div>
  <div className="px-1 py-3">
    <p className="text-sm text-neutral-500">{brand}</p>
    <p className="font-medium">{title}</p>
    <p className="mt-1 text-sm font-semibold">{price}</p>
  </div>
</div>
```

### Hero Section — Minimal Luxury

```tsx
// Full-bleed image, centered text, high contrast overlay
<section className="relative h-[90vh] overflow-hidden">
  <img className="absolute inset-0 h-full w-full object-cover" src={hero} alt="" />
  <div className="absolute inset-0 bg-black/30" />
  <div className="relative flex h-full items-center justify-center text-center text-white">
    <div className="max-w-2xl px-4">
      <p className="mb-4 text-sm font-medium uppercase tracking-widest opacity-80">
        New Collection
      </p>
      <h1 className="text-5xl font-bold tracking-tight md:text-7xl">
        {headline}
      </h1>
      <a href={cta.href}
        className="mt-8 inline-block bg-white px-8 py-4 text-sm font-semibold text-black hover:bg-neutral-100 transition-colors">
        {cta.label}
      </a>
    </div>
  </div>
</section>
```

### Section Wrapper — Consistent Rhythm

```tsx
// Every page section uses this
<section className="mx-auto max-w-7xl px-4 py-16 sm:px-6 sm:py-24 lg:px-8">
  <div className="mb-10 flex items-end justify-between">
    <div>
      <p className="text-sm font-medium uppercase tracking-widest text-neutral-500">
        {eyebrow}
      </p>
      <h2 className="mt-1 text-3xl font-bold tracking-tight">{title}</h2>
    </div>
    <a href={seeAll} className="text-sm underline underline-offset-4">See all</a>
  </div>
  {children}
</section>
```

---

## Animation Patterns (Framer Motion)

```tsx
// Stagger grid items on enter
const container = {
  hidden: { opacity: 0 },
  show: { opacity: 1, transition: { staggerChildren: 0.08 } }
}
const item = {
  hidden: { opacity: 0, y: 20 },
  show: { opacity: 1, y: 0, transition: { duration: 0.4, ease: 'easeOut' } }
}

<motion.div variants={container} initial="hidden" whileInView="show" viewport={{ once: true }}>
  {products.map(p => (
    <motion.div key={p.id} variants={item}>
      <ProductCard {...p} />
    </motion.div>
  ))}
</motion.div>
```

---

## Tailwind Quick Reference

| Purpose | Classes |
|---------|---------|
| Premium heading | `text-4xl font-bold tracking-tight` |
| Subtle label | `text-xs font-medium uppercase tracking-widest text-neutral-500` |
| Smooth hover | `transition-all duration-200 ease-out` |
| Card shadow | `shadow-sm hover:shadow-md transition-shadow` |
| Overlay | `bg-black/40` |
| Container | `mx-auto max-w-7xl px-4 sm:px-6 lg:px-8` |
| Section spacing | `py-16 sm:py-24` |
| CTA button | `bg-black text-white px-8 py-3 text-sm font-semibold hover:bg-neutral-800` |
| Ghost button | `border border-black px-8 py-3 text-sm font-semibold hover:bg-black hover:text-white` |

---

## Common Mistakes & Fixes

| Mistake | Fix |
|---------|-----|
| Pure white background | Use `bg-neutral-50` or `bg-stone-50` |
| Random border-radius | Pick one: `rounded-xl` for cards, `rounded-full` for badges |
| Too many colors | Max 3: neutral, primary, accent |
| No hover on cards | Always add `group` + hover child transitions |
| Text too close to edge | Add `px-4 sm:px-6 lg:px-8` container |
| Images not loading → blank space | Always set `aspect-ratio` + `object-cover` |
| CTA lost in page | Make it sticky on mobile or pin it above fold |
| No skeleton/loading | Add `animate-pulse bg-neutral-200` placeholders |
| Inconsistent image sizes | Force consistent aspect ratio in CSS |
| Generic sans-serif | Use Inter + set `font-feature-settings: 'cv11'` for better aesthetics |

---

## Red Flags — Redo It If You See These

- Button with no hover state
- Cards without consistent padding
- Mixed border-radius values across similar components
- Section with no vertical breathing room (`py < 12`)
- Product image without fixed aspect ratio
- CTA that blends into background
- Text running edge-to-edge on mobile
- Zero animation on page load
- Pure `#000000` black or `#ffffff` white as primary background
