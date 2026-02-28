# Scrollytelling Portfolio - Architecture & Concept Plan

## 🎨 Concept: "Signal & Noise"

A dark, cinematic portfolio that tells your story as a **transmission being received** — like tuning into a radio frequency from deep space. As the user scrolls, they "decode" more of your signal: who you are, what you've built, what you know, and how to reach you.

The visual language blends **monochrome minimalism** with bursts of accent color, glitch aesthetics, and smooth GSAP-driven transitions powered by `@basementstudio/scrollytelling`.

---

## 🧭 Scroll Journey - Section Breakdown

```mermaid
flowchart TD
    A[Section 1: Signal Acquired - Hero] --> B[Section 2: Identity Decoded - About]
    B --> C[Section 3: Transmission Log - Projects]
    C --> D[Section 4: Frequency Map - Skills/Tech]
    D --> E[Section 5: Open Channel - Contact]
```

### Section 1: "Signal Acquired" — Hero
- **Behavior**: Full-viewport pinned section. As user scrolls, static noise resolves into your name/title
- **Scrollytelling primitives**: `Pin` + `Animation`
- **Animations**:
  - CSS filter noise effect fades from 100% to 0% opacity
  - Your name types in character by character via scroll progress
  - Subtitle fades up: role/tagline
  - A subtle scan-line overlay sweeps down
- **Visual**: Dark background, monospace typography, green/cyan accent

### Section 2: "Identity Decoded" — About Me
- **Behavior**: Horizontal-feeling section using pin. Content panels slide in from the right as you scroll vertically
- **Scrollytelling primitives**: `Pin` + `Animation` + `Parallax`
- **Animations**:
  - Profile image dissolves in with a glitch effect
  - Bio text reveals line by line
  - Background parallax layer with faint grid/circuit pattern
  - Stats/metrics counter animate up
- **Visual**: Split layout — image left, text right. Parallax depth layers

### Section 3: "Transmission Log" — Projects
- **Behavior**: Pinned showcase. Each project is a "log entry" that transitions in/out
- **Scrollytelling primitives**: `Pin` + `Animation` + `Waypoint`
- **Animations**:
  - Project cards scale up from 0.8 to 1.0 as they enter focus
  - Screenshots/mockups have a parallax float effect
  - Tech tags fade in sequentially
  - Progress indicator on the side shows which project is active
  - `Waypoint` triggers to update active project indicator
- **Visual**: Card-based with screenshot, title, description, tech stack, and links

### Section 4: "Frequency Map" — Skills & Tech Stack
- **Behavior**: Skills visualized as a constellation/node map that connects as you scroll
- **Scrollytelling primitives**: `Animation` + `Parallax`
- **Animations**:
  - Skill nodes fade in one by one
  - Connection lines draw between related skills using SVG path animation
  - Category labels appear with stagger
  - Background star-field parallax
- **Visual**: Node-graph aesthetic with skill icons, connecting lines, category groupings

### Section 5: "Open Channel" — Contact
- **Behavior**: Final section, the signal completes — CTA to connect
- **Scrollytelling primitives**: `Animation` + `Waypoint`
- **Animations**:
  - "Transmission complete" message types in
  - Contact links/social icons fade in with stagger
  - Email/form appears
  - `Waypoint` triggers a final confetti or signal burst effect
- **Visual**: Clean, focused CTA. Large typography. Social links with hover effects

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | **Next.js 14+** with App Router |
| Scrollytelling | **@basementstudio/scrollytelling** |
| Animation Engine | **GSAP** - provided via scrollytelling |
| Styling | **Tailwind CSS** |
| Typography | **Google Fonts** - Space Mono + Inter |
| Icons | **Lucide React** |
| Deployment | Vercel |

---

## 📁 Project Structure

```
portofolio/
├── public/
│   ├── images/
│   │   ├── profile.jpg
│   │   ├── projects/
│   │   │   ├── project-1.png
│   │   │   ├── project-2.png
│   │   │   └── project-3.png
│   │   └── noise-texture.png
│   └── fonts/
├── src/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   └── globals.css
│   ├── components/
│   │   ├── sections/
│   │   │   ├── HeroSection.tsx
│   │   │   ├── AboutSection.tsx
│   │   │   ├── ProjectsSection.tsx
│   │   │   ├── SkillsSection.tsx
│   │   │   └── ContactSection.tsx
│   │   ├── ui/
│   │   │   ├── GlitchText.tsx
│   │   │   ├── TypewriterScroll.tsx
│   │   │   ├── NoiseOverlay.tsx
│   │   │   ├── ScanLine.tsx
│   │   │   ├── ProjectCard.tsx
│   │   │   ├── SkillNode.tsx
│   │   │   └── ScrollProgress.tsx
│   │   └── layout/
│   │       ├── Navigation.tsx
│   │       └── Footer.tsx
│   ├── data/
│   │   ├── projects.ts
│   │   ├── skills.ts
│   │   └── personal.ts
│   ├── lib/
│   │   └── utils.ts
│   └── styles/
│       └── animations.css
├── tailwind.config.ts
├── tsconfig.json
├── package.json
└── next.config.js
```

---

## 🎬 Key Scrollytelling Patterns

### Pattern 1: Pinned Section with Scroll-Animated Content
```
Scrollytelling > Pin > Animation children
```
Used in: Hero, About, Projects

### Pattern 2: Parallax Depth Layers
```
Scrollytelling > Parallax on background + Animation on foreground
```
Used in: About, Skills

### Pattern 3: Waypoint-Triggered State Changes
```
Scrollytelling > Waypoint callbacks update React state > conditional rendering
```
Used in: Projects active indicator, Contact final effect

---

## 🎨 Design Tokens

```
Colors:
  --bg-primary: #0a0a0a      // Deep black
  --bg-secondary: #111111     // Slightly lighter
  --text-primary: #e0e0e0     // Off-white
  --text-secondary: #888888   // Muted gray
  --accent: #00ff88           // Matrix green
  --accent-alt: #00d4ff       // Cyan blue
  --danger: #ff3366           // For glitch/error effects

Typography:
  --font-mono: Space Mono     // Headings, code-like text
  --font-sans: Inter          // Body text

Spacing:
  Section height: 300vh-500vh  // Enough scroll distance for animations
  Content max-width: 1200px
```

---

## 📱 Responsive Strategy

- **Desktop**: Full scrollytelling experience with all animations
- **Tablet**: Simplified parallax, maintained pin sections
- **Mobile**: Graceful degradation — pins still work, complex animations simplified, touch-scroll optimized

The scrollytelling library handles GSAP ScrollTrigger responsive behavior. We ensure all content is accessible without JavaScript via SSR from Next.js.
