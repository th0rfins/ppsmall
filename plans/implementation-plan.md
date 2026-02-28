# Implementation Plan — Network Engineer Scrollytelling Portfolio

## Overview

Build a Next.js 14 scrollytelling portfolio with a **Cisco Packet Tracer** aesthetic. The user scrolls through 5 sections that simulate building and inspecting a network topology. Based on [`plans/wireframe-network.html`](plans/wireframe-network.html).

---

## Architecture Diagram

```mermaid
flowchart TD
    A[app/page.tsx - Root Orchestrator] --> B[Layout Shell]
    A --> C[Section 1: BootSequence]
    A --> D[Section 2: ShowRunningConfig]
    A --> E[Section 3: BuildTopology]
    A --> F[Section 4: ProtocolStack]
    A --> G[Section 5: PingSuccess]

    B --> B1[Toolbar - fixed nav]
    B --> B2[StatusBar - fixed footer]
    B --> B3[CanvasGrid - background]

    C --> C1[TerminalWindow]
    C --> C2[TerminalLine - scroll-driven reveal]

    D --> D1[ConfigTerminal - left panel]
    D --> D2[DeviceInfoPanel - right panel]
    D --> D3[Waypoint - sync panels]

    E --> E1[TopologyCanvas - SVG layer]
    E --> E2[DeviceNode - router/switch/server/pc]
    E --> E3[CableLayer - SVG paths with strokeDashoffset]
    E --> E4[PacketDot - animated circle on path]
    E --> E5[ProjectDetailPanel - bottom overlay]
    E --> E6[Waypoint - switch active project]

    F --> F1[OSILayer - 7 layers]
    F --> F2[SkillChip - stagger animation]
    F --> F3[PacketTravelIndicator]

    G --> G1[PingSequence - terminal output]
    G --> G2[ContactLinkCard - stagger reveal]
    G --> G3[PacketBuilderForm - contact form]
    G --> G4[Waypoint - success trigger]
```

---

## Phase 1: Project Scaffold

### Commands
```bash
npx create-next-app@latest portfolio --typescript --tailwind --app --src-dir --import-alias "@/*"
cd portfolio
npm install @basementstudio/scrollytelling gsap
npm install lucide-react
npm install @types/gsap
```

### Files Created
- `portfolio/` — root Next.js project
- `portfolio/package.json` — with all dependencies
- `portfolio/tailwind.config.ts` — extended with design tokens
- `portfolio/tsconfig.json` — path aliases
- `portfolio/next.config.js` — transpile packages config

### Key Config: `next.config.js`
```js
// Must transpile scrollytelling for App Router
transpilePackages: ['@basementstudio/scrollytelling']
```

---

## Phase 2: Design System

### Tailwind Config Extensions (`tailwind.config.ts`)
```ts
colors: {
  canvas: '#e8edf2',
  'canvas-dark': '#dce3eb',
  terminal: '#1a1b26',
  'terminal-alt': '#24283b',
  panel: '#ffffff',
  'text-primary': '#2d3748',
  'text-secondary': '#718096',
  'text-muted': '#a0aec0',
  'term-green': '#9ece6a',
  'term-dim': '#565f89',
  'term-cmd': '#7aa2f7',
  'term-str': '#e0af68',
  'term-err': '#f7768e',
  'accent-blue': '#3182ce',
  'accent-green': '#48bb78',
  'accent-purple': '#9f7aea',
  'accent-orange': '#ed8936',
  'accent-red': '#e53e3e',
  'cable-ethernet': '#3182ce',
  'cable-serial': '#e53e3e',
  'cable-fiber': '#f6ad55',
}
fontFamily: {
  mono: ['JetBrains Mono', 'monospace'],
  sans: ['Inter', 'sans-serif'],
}
```

### Global CSS (`src/app/globals.css`)
- Import JetBrains Mono + Inter from Google Fonts
- CSS custom properties matching wireframe `:root` vars
- Canvas grid background utility class
- Terminal cursor blink keyframe
- Scrollbar styling for terminal panels

---

## Phase 3: Layout Shell

### `src/components/layout/Toolbar.tsx`
- Fixed top bar, height 48px, white background, blue border-bottom
- Left: Logo `EMAA.NET` with network icon
- Center: Tool buttons (Select, Cable, Inspect, Simulate) — decorative, no function
- Right: Nav items (Boot, Config, Topology, Stack, Ping) — scroll-to-section on click
- Active nav item updates via `activeSection` prop from parent state

### `src/components/layout/StatusBar.tsx`
- Fixed bottom bar, height 28px, blue background
- Items: `● Realtime Mode`, `Packets: N`, `Devices: N`, `Uptime: 99.9%`
- Right: Scroll progress bar (0–100%) driven by `useScrollProgress` hook
- Packet count increments via Waypoint callbacks

### `src/components/layout/CanvasGrid.tsx`
- Fixed full-viewport div with CSS grid background pattern
- `pointer-events: none`, `z-index: 0`
- Grid color: `rgba(49, 130, 206, 0.08)`, size 40×40px

### `src/hooks/useScrollProgress.ts`
- Returns `scrollProgress` (0–1) using `window.scrollY`
- Throttled with `requestAnimationFrame`

### `src/app/page.tsx`
- Manages `activeSection` state (string)
- Manages `packetCount` state (number)
- Renders: `CanvasGrid`, `Toolbar`, `StatusBar`, all 5 sections
- Passes callbacks to sections for Waypoint triggers

---

## Phase 4: Data Layer

### `src/data/personal.ts`
```ts
export const personal = {
  name: 'EMAA',
  role: 'Full Stack Developer',
  hostname: 'EMAA',
  model: 'ROUTER-2900',
  experience: '3+',
  projects: '15+',
  clients: '5+',
  uptime: '99.9%',
  email: 'hello@emaa.dev',
  github: 'github.com/emaa',
  linkedin: 'linkedin.com/in/emaa',
  twitter: '@emaa',
  bio: 'Passionate full-stack developer',
  configLines: [...] // array of terminal config lines
}
```

### `src/data/projects.ts`
```ts
export interface Project {
  id: string           // LOG_001, LOG_002, etc.
  name: string
  description: string
  tags: { label: string; color: 'blue'|'green'|'purple'|'orange' }[]
  demoUrl: string
  codeUrl: string
  devices: DeviceNode[]  // topology devices for this project
  cables: Cable[]        // connections between devices
}
export const projects: Project[] = [...]
```

### `src/data/skills.ts`
```ts
export interface OSILayer {
  number: 1|2|3|4|5|6|7
  name: string
  protocol: string
  skills: string[]
}
export const osiLayers: OSILayer[] = [...]
```

### `src/data/topology.ts`
```ts
export interface DeviceNode {
  id: string
  type: 'router'|'switch'|'server'|'pc'
  label: string
  sublabel: string
  emoji: string
  x: number   // position on canvas (percentage)
  y: number
  ledStatus: 'green'|'orange'|'red'
  projectId: string
}
export interface Cable {
  id: string
  from: string  // device id
  to: string
  type: 'ethernet'|'serial'|'fiber'
  dim?: boolean
  projectId: string
}
```

---

## Phase 5: Section 1 — BootSequence (Hero)

### File: `src/components/sections/BootSequence.tsx`

**Scrollytelling Pattern:** `Scrollytelling > Pin > Animation`

**Scroll height:** `400vh`

**Structure:**
```
<Scrollytelling>
  <Pin childHeight="100vh" top={48}>
    <TerminalWindow title="emaa@router — bash — 80×24">
      {bootLines.map((line, i) => (
        <Animation
          tween={{ target: `#boot-line-${i}`, from: { opacity: 0, y: 8 }, to: { opacity: 1, y: 0 } }}
          start={`${i * 5}%`}
          end={`${i * 5 + 8}%`}
        >
          <TerminalLine id={`boot-line-${i}`} {...line} />
        </Animation>
      ))}
      <Animation tween={{ target: '#ascii-art', from: { opacity: 0 }, to: { opacity: 1 } }}
        start="50%" end="60%">
        <AsciiArt />
      </Animation>
      <Animation tween={{ target: '#boot-prompt', from: { opacity: 0 }, to: { opacity: 1 } }}
        start="80%" end="90%">
        <TerminalPrompt />
      </Animation>
    </TerminalWindow>
  </Pin>
</Scrollytelling>
```

### Sub-components:
- `src/components/ui/TerminalWindow.tsx` — reusable terminal chrome (titlebar + dots + body)
- `src/components/ui/TerminalLine.tsx` — single line with color variant prop
- `src/components/ui/AsciiArt.tsx` — ASCII name art, monospace, blue color

---

## Phase 6: Section 2 — ShowRunningConfig (About)

### File: `src/components/sections/ShowRunningConfig.tsx`

**Scrollytelling Pattern:** `Scrollytelling > Pin > Animation + Waypoint`

**Scroll height:** `300vh`

**Structure:**
```
<Scrollytelling>
  <Pin childHeight="100vh" top={48}>
    <div class="grid grid-cols-2 gap-8">
      <!-- Left: Config Terminal -->
      <ConfigTerminal>
        {configLines.map((line, i) => (
          <Animation start={`${i*4}%`} end={`${i*4+5}%`}>
            <ConfigLine lineNum={i+1} {...line} />
          </Animation>
        ))}
        <Waypoint at="30%" onEnter={() => setActiveBlock('bio')} />
        <Waypoint at="55%" onEnter={() => setActiveBlock('skills')} />
        <Waypoint at="80%" onEnter={() => setActiveBlock('stats')} />
      </ConfigTerminal>

      <!-- Right: Device Info Panel -->
      <DeviceInfoPanel activeBlock={activeBlock} />
    </div>
  </Pin>
</Scrollytelling>
```

### Sub-components:
- `src/components/ui/ConfigLine.tsx` — line number + syntax-colored content
- `src/components/ui/DeviceInfoPanel.tsx` — profile card with photo, stats, interface status
- `src/components/ui/InterfaceRow.tsx` — interface name + UP/DOWN badge + description

**Waypoint behavior:**
- `bio` block → highlight Bio/0 interface row, show bio description
- `skills` block → highlight Skills/0, show tech stack
- `stats` block → highlight Stats/0, animate stat counters

---

## Phase 7: Section 3 — BuildTopology (Projects)

### File: `src/components/sections/BuildTopology.tsx`

**Scrollytelling Pattern:** `Scrollytelling > Pin > Animation + Waypoint`

**Scroll height:** `500vh`

**This is the most complex section.**

**Structure:**
```
<Scrollytelling>
  <Pin childHeight="100vh" top={48}>
    <TopologyCanvas>
      <CableLayer cables={cables} activeProjectId={activeProject} />
      {devices.map(device => (
        <Animation
          tween={{ target: `#device-${device.id}`, from: { opacity: 0, scale: 0.5 }, to: { opacity: 1, scale: 1 } }}
          start={device.revealAt}
          end={device.revealAt + 8 + '%'}
        >
          <DeviceNode key={device.id} {...device} onClick={() => setActiveProject(device.projectId)} />
        </Animation>
      ))}
      <PacketLayer cables={cables} activeProjectId={activeProject} />
      <ProjectDetailPanel project={activeProjectData} />
    </TopologyCanvas>

    <Waypoint at="20%" onEnter={() => setActiveProject('project-1')} />
    <Waypoint at="50%" onEnter={() => setActiveProject('project-2')} />
    <Waypoint at="75%" onEnter={() => setActiveProject('project-3')} />
  </Pin>
</Scrollytelling>
```

### Sub-components:

#### `src/components/ui/TopologyCanvas.tsx`
- Relative positioned container, 500px height
- White background, border, shadow
- Inner grid pattern (30×30px)
- Overflow hidden

#### `src/components/ui/DeviceNode.tsx`
```ts
interface DeviceNodeProps {
  id: string
  type: 'router'|'switch'|'server'|'pc'
  label: string
  sublabel: string
  emoji: string
  x: number  // left % or px
  y: number  // top % or px
  ledStatus: 'green'|'orange'|'red'
  isActive: boolean
  onClick: () => void
}
```
- Absolute positioned
- Icon box with type-specific gradient + border color
- LED dot (top-right corner)
- Label below
- Hover: scale(1.1), glow shadow
- Active: highlighted border

#### `src/components/ui/CableLayer.tsx`
- SVG overlay, `position: absolute, inset: 0`
- `viewBox="0 0 1200 500"`
- Renders `<line>` elements per cable
- Cable types: ethernet (solid blue), serial (dashed red), fiber (thick orange)
- Inactive cables: `opacity: 0.2, stroke-dasharray: 4 4`
- **Animation:** `strokeDashoffset` from full length to 0 via GSAP/scrollytelling `Animation`
- Each cable has a `data-length` attribute for dash calculation

#### `src/components/ui/PacketDot.tsx`
- SVG `<circle>` with green fill + glow filter
- Animated along cable path using GSAP `motionPath` or SVG `<animateMotion>`
- Only active on cables belonging to `activeProjectId`
- Loops continuously while active

#### `src/components/ui/ProjectDetailPanel.tsx`
- Absolute bottom overlay inside canvas
- Shows: project number, name, description, tech tags, demo/code links
- Transitions between projects with fade animation
- Waypoint-driven update

---

## Phase 8: Section 4 — ProtocolStack (Skills)

### File: `src/components/sections/ProtocolStack.tsx`

**Scrollytelling Pattern:** `Scrollytelling > Animation + Parallax`

**Scroll height:** `300vh`

**Structure:**
```
<Scrollytelling>
  <Pin childHeight="100vh" top={48}>
    <div class="skills-container">
      <Parallax tween={{ y: -30 }}>
        <SectionHeader label="// Protocol Stack" title="Skills & Technologies" />
      </Parallax>

      <OSIStack>
        {osiLayers.map((layer, i) => (
          <Animation
            tween={{ target: `#layer-${layer.number}`, from: { opacity: 0, x: -40 }, to: { opacity: 1, x: 0 } }}
            start={`${(7-i) * 12}%`}
            end={`${(7-i) * 12 + 10}%`}
          >
            <OSILayer key={layer.number} {...layer}>
              {layer.skills.map((skill, j) => (
                <Animation
                  tween={{ target: `#chip-${layer.number}-${j}`, from: { opacity: 0, scale: 0.8 }, to: { opacity: 1, scale: 1 } }}
                  start={`${(7-i) * 12 + 5 + j * 2}%`}
                  end={`${(7-i) * 12 + 8 + j * 2}%`}
                >
                  <SkillChip id={`chip-${layer.number}-${j}`} label={skill} />
                </Animation>
              ))}
            </OSILayer>
          </Animation>
        ))}
        <PacketTravelIndicator />
      </OSIStack>
    </div>
  </Pin>
</Scrollytelling>
```

### Sub-components:

#### `src/components/ui/OSILayer.tsx`
```ts
interface OSILayerProps {
  number: 1|2|3|4|5|6|7
  name: string
  protocol: string
  children: React.ReactNode  // skill chips
  isActive?: boolean
}
```
- Grid layout: `50px | 200px | 1fr`
- Layer number cell: colored background per layer (L7=red → L1=purple)
- Layer info: name + protocol
- Skills area: flex-wrap chip container

#### `src/components/ui/SkillChip.tsx`
- Pill shape, monospace font
- Default: gray bg, muted text
- Active: blue tint bg, blue text, blue border

#### `src/components/ui/PacketTravelIndicator.tsx`
- Absolute right side of OSI stack
- Vertical line with gradient (blue → transparent)
- Packet emoji that travels upward via Parallax or Animation

---

## Phase 9: Section 5 — PingSuccess (Contact)

### File: `src/components/sections/PingSuccess.tsx`

**Scrollytelling Pattern:** `Scrollytelling > Animation + Waypoint`

**Scroll height:** `200vh`

**Structure:**
```
<Scrollytelling>
  <Pin childHeight="100vh" top={48}>
    <TerminalWindow title="ping emaa.dev">
      <!-- Ping command lines reveal -->
      <Animation start="5%" end="15%">
        <PingCommandLines />
      </Animation>

      <!-- Ping dots appear one by one -->
      {[0,1,2,3,4].map(i => (
        <Animation start={`${20 + i*8}%`} end={`${25 + i*8}%`}
          tween={{ target: `#ping-dot-${i}`, from: { opacity: 0, scale: 0 }, to: { opacity: 1, scale: 1 } }}>
          <PingDot id={`ping-dot-${i}`} />
        </Animation>
      ))}

      <!-- Success message -->
      <Animation start="65%" end="75%">
        <PingSuccessLine />
      </Animation>

      <!-- Contact links stagger -->
      {contactLinks.map((link, i) => (
        <Animation start={`${75 + i*5}%`} end={`${80 + i*5}%`}>
          <ContactLinkCard {...link} />
        </Animation>
      ))}

      <!-- Contact form -->
      <Animation start="90%" end="100%">
        <PacketBuilderForm />
      </Animation>

      <!-- Waypoint for success effect -->
      <Waypoint at="70%" onEnter={onPingSuccess} />
    </TerminalWindow>
  </Pin>
</Scrollytelling>
```

### Sub-components:

#### `src/components/ui/PingDot.tsx`
- Green circle, glow shadow
- Dim variant: gray, no glow

#### `src/components/ui/ContactLinkCard.tsx`
```ts
interface ContactLinkCardProps {
  icon: string
  name: string
  value: string
  href: string
  isActive?: boolean
}
```
- Dark terminal-alt background
- Hover: blue border + blue tint bg
- Active: blue border

#### `src/components/ui/PacketBuilderForm.tsx`
- Fields: `src:` (name), `dst:` (email), `payload:` (message textarea)
- Terminal-styled inputs: dark bg, monospace, blue label
- Submit button: green bg, dark text, `>>> SEND PACKET`
- Form action: `mailto:` or API route

---

## Component Tree Summary

```
src/
├── app/
│   ├── layout.tsx              — HTML shell, fonts, metadata
│   ├── page.tsx                — Root: state, section orchestration
│   └── globals.css             — Design tokens, utilities
├── components/
│   ├── layout/
│   │   ├── Toolbar.tsx         — Fixed top nav
│   │   ├── StatusBar.tsx       — Fixed bottom bar
│   │   └── CanvasGrid.tsx      — Background grid
│   ├── sections/
│   │   ├── BootSequence.tsx    — Hero: terminal boot
│   │   ├── ShowRunningConfig.tsx — About: config reveal
│   │   ├── BuildTopology.tsx   — Projects: network canvas
│   │   ├── ProtocolStack.tsx   — Skills: OSI layers
│   │   └── PingSuccess.tsx     — Contact: ping terminal
│   └── ui/
│       ├── TerminalWindow.tsx  — Reusable terminal chrome
│       ├── TerminalLine.tsx    — Single colored terminal line
│       ├── ConfigLine.tsx      — Numbered config line
│       ├── AsciiArt.tsx        — ASCII name display
│       ├── DeviceInfoPanel.tsx — About right panel
│       ├── InterfaceRow.tsx    — Interface status row
│       ├── TopologyCanvas.tsx  — Project canvas wrapper
│       ├── DeviceNode.tsx      — Network device icon
│       ├── CableLayer.tsx      — SVG cable overlay
│       ├── PacketDot.tsx       — Animated packet circle
│       ├── ProjectDetailPanel.tsx — Active project info
│       ├── OSILayer.tsx        — Single OSI layer row
│       ├── SkillChip.tsx       — Skill pill badge
│       ├── PacketTravelIndicator.tsx — Vertical packet animation
│       ├── PingDot.tsx         — Ping result dot
│       ├── ContactLinkCard.tsx — Social/contact link
│       └── PacketBuilderForm.tsx — Contact form
├── data/
│   ├── personal.ts             — Name, bio, stats, config lines
│   ├── projects.ts             — Project list with topology data
│   ├── skills.ts               — OSI layers + skill chips
│   └── topology.ts             — Device + cable type definitions
├── hooks/
│   ├── useScrollProgress.ts    — Global scroll 0-1
│   └── useActiveSection.ts     — Current section tracker
└── lib/
    └── utils.ts                — cn(), clamp(), etc.
```

---

## Scrollytelling Primitive Usage Map

| Section | Pin | Animation | Waypoint | Parallax |
|---------|-----|-----------|----------|---------|
| BootSequence | ✅ 400vh | ✅ per line reveal | — | — |
| ShowRunningConfig | ✅ 300vh | ✅ config lines | ✅ panel sync | — |
| BuildTopology | ✅ 500vh | ✅ device drop-in, cable draw | ✅ project switch | — |
| ProtocolStack | ✅ 300vh | ✅ layer + chip stagger | — | ✅ header |
| PingSuccess | ✅ 200vh | ✅ ping dots, links | ✅ success trigger | — |

---

## Asset Structure

```
public/
├── images/
│   ├── profile.jpg             — Profile photo (swap-ready)
│   └── projects/
│       ├── project-1.png
│       ├── project-2.png
│       └── project-3.png
└── icons/
    ├── device-router.svg       — Swap-ready device icons
    ├── device-switch.svg
    ├── device-server.svg
    └── device-pc.svg
```

**Icon swap strategy:** All device icons referenced via `src/data/topology.ts` `iconPath` field. Change one string to swap all instances.

---

## Key Implementation Notes

### Cable Draw Animation
```ts
// CableLayer.tsx — strokeDashoffset technique
// 1. Measure cable length: pathElement.getTotalLength()
// 2. Set initial: strokeDasharray = length, strokeDashoffset = length
// 3. Animate: strokeDashoffset from length → 0
// Use GSAP via scrollytelling Animation tween
```

### Packet Motion Along Path
```ts
// PacketDot.tsx — SVG animateMotion
<animateMotion dur="2s" repeatCount="indefinite">
  <mpath href="#cable-path-id" />
</animateMotion>
// OR GSAP MotionPath plugin if more control needed
```

### Waypoint Project Switch
```ts
// BuildTopology.tsx
<Waypoint
  at="33%"
  onEnter={() => {
    setActiveProject('project-2')
    incrementPacketCount()
  }}
  onLeaveBack={() => setActiveProject('project-1')}
/>
```

### Performance Considerations
- Use `will-change: transform` on animated elements
- Debounce scroll listeners
- SVG cable paths pre-calculated, not recalculated on scroll
- `React.memo` on DeviceNode, OSILayer, SkillChip
- Lazy load sections below fold

---

## Phase 10: Polish Checklist

- [ ] Mobile: hide toolbar tools + nav items, simplify topology to list view
- [ ] Reduced motion: `prefers-reduced-motion` media query disables animations
- [ ] Keyboard navigation: section skip links
- [ ] SEO: metadata in `layout.tsx`, OG image
- [ ] Performance: Lighthouse audit, fix CLS issues
- [ ] Accessibility: ARIA labels on interactive elements
- [ ] Error boundaries around scrollytelling sections
