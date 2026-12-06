# Cloud Nine Milk Tea

**[Live Demo → cloud-nine-milk-tea.vercel.app](https://cloud-nine-milk-tea.vercel.app/)**

A minimalist editorial concept landing page for **Cloud Nine Milk Tea**, a fictional small-batch neighborhood tea bar in Portland. Built with **React 19, TypeScript, Vite 7, Tailwind CSS v4, and Motion** to showcase typography, restrained visual hierarchy, responsive layout craft, and WAI-ARIA accessibility.

![Cloud Nine Milk Tea editorial landing page](docs/screenshots/desktop-1440-hero.jpg)

## Tech Stack

- **Framework & Language**: React 19, strict TypeScript (`strict`, `noUncheckedIndexedAccess`, `noUnusedLocals`)
- **Build & Styling**: Vite 7, Tailwind CSS v4 (`@tailwindcss/vite`, `@theme` design tokens)
- **Motion & Icons**: `motion` (`<MotionConfig reducedMotion="user">`), `lucide-react`
- **Typography**: Self-hosted `@fontsource/cormorant-garamond` & `@fontsource/dm-sans` (latin subset)
- **Deployment & CI**: Vercel (`vercel.json` with security headers) & GitHub Actions CI

## Highlights

- **Editorial visual system**: Warm paper (`#FAF7F2`), linen (`#F1EBE1`), deep espresso (`#1F1A17`), and roasted oolong (`#7F5534`) tokens with WCAG AA+ contrast across light and dark espresso surfaces.
- **Filterable 20-drink menu**: 6 category tabs with keyboard navigation (`ArrowLeft`, `ArrowRight`, `Home`, `End`, roving `tabIndex`), animated underline, and crossfade transitions.
- **Interactive *Anatomy of a Pour* SVG diagram**: Custom `MilkTeaCup` illustration (`src/components/MilkTeaCup.tsx`) with 4 selectable drink palettes (hiding pearls on pearl-free pours) that also serves as an automatic fallback if any local photo fails to load.
- **Handcrafted architectural street map**: Pure inline SVG map in `VisitSection` with zero third-party map SDK weight.
- **Accessible navigation & motion**: Skip-to-content link, scroll-spy active section highlighting (`useActiveSection`) with `scroll-mt-20` offsets, click-outside/Escape mobile drawer focus management, and full `prefers-reduced-motion` support.

## Design & Engineering Decisions

- **Intentional static editorial scope**: Focused purely on front-end craft (brand storytelling, signature gallery, interactive category menu, craft diagram, and location details) rather than adding mock checkout/backend boilerplate.
- **Zero third-party runtime dependencies**: Fonts (`@fontsource`) and Pexels drink photography (`public/images/`) are bundled/served locally—no external font CDNs, hotlinked images, or map iframes.
- **Strict TypeScript data modeling**: Menu items, category unions, and cup color palettes live in strongly typed `readonly` structures (`src/data/menu.ts`, `src/config.ts`) so invalid category IDs or palette keys fail at compile time.
- **Resilient media handling**: `Photo` tracks failed image URLs by `src` (resetting cleanly if `src` changes) and falls back to a color-matched `<MilkTeaCup>` SVG rather than a broken image icon.

## Local Development

Requires **Node.js 20.19+** or **22.12+**.

```bash
# Install dependencies
npm install

# Start the development server
npm run dev

# Type-check with strict TypeScript
npm run typecheck

# Type-check and build for production (tsc --noEmit && vite build)
npm run build

# Preview the production build locally
npm run preview
```

## Project Structure

```text
cloud-nine-milk-tea/
├── .github/workflows/ci.yml        # GitHub Actions CI (typecheck + build on Node 22)
├── index.html                      # Page shell, canonical URL, Open Graph & Twitter meta tags
├── vercel.json                     # Vite deployment config & security headers
├── LICENSE                         # MIT License
├── package.json                    # Scripts (dev, typecheck, build, preview)
├── tsconfig.json                   # Strict TypeScript compiler configuration
├── vite.config.ts                  # Vite + React + Tailwind CSS v4 config
├── docs/screenshots/               # Optimized hero preview for README
├── public/
│   ├── favicon.svg                 # Minimalist tea-cup SVG favicon
│   ├── og-image.jpg                # 1200×630 landscape Open Graph preview card
│   └── images/                     # Local Pexels drink & interior photos + CREDITS.md
└── src/
    ├── main.tsx                    # Entry point + self-hosted @fontsource imports
    ├── App.tsx                     # Page composition & MotionConfig
    ├── index.css                   # Tailwind v4 @theme design tokens & base styles
    ├── config.ts                   # Brand details, address, hours, navigation, project metadata
    ├── data/menu.ts                # Typed 20-drink menu, signatures, bar notes & cup palettes
    ├── hooks/useActiveSection.ts   # Scroll-spy active section tracking (with bottom-of-page handling)
    └── components/
        ├── Header.tsx              # Sticky navigation bar + accessible mobile drawer
        ├── Hero.tsx                # Asymmetric editorial hero & framed tea photography
        ├── SignatureShowcase.tsx   # Four house signature pours gallery
        ├── MenuShowcase.tsx        # Keyboard-accessible 20-drink filterable menu & bar notes
        ├── StorySection.tsx        # Brand story, craft pillars & interactive cup anatomy
        ├── VisitSection.tsx        # Address, hours table & architectural street map SVG
        ├── Footer.tsx              # Dark espresso footer with concept-project note & repo link
        ├── MilkTeaCup.tsx          # Configurable inline SVG tea glass illustration
        ├── Photo.tsx               # Local image component with MilkTeaCup fallback
        └── Reveal.tsx              # Reduced-motion-aware scroll reveal wrapper
```

## License

MIT © 2026 Joshua Romero Silvestre — see [LICENSE](LICENSE). Photo credits are listed in [public/images/CREDITS.md](public/images/CREDITS.md).
