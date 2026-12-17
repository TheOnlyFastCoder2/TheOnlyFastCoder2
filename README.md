<div align="center">

<img src="https://raw.githubusercontent.com/TheOnlyFastCoder2/TheOnlyFastCoder2/main/assets/gif/banner.gif" alt="Alexander — profile banner" width="100%" />

# Hi, I'm Alexander 👋

**Frontend Developer · Creator & Representative of QuarkHz**

I build reactive web experiences, developer tools and interactive graphics.
My main project is **QuarkHz**, a TypeScript ecosystem for fine-grained reactivity.

📍 Bishkek, Kyrgyzstan (UTC+6) · Open to remote frontend roles

[**QuarkHz Documentation**](https://quark-docs.vercel.app/) · [Telegram](https://t.me/qtpy53) · [GitHub](https://github.com/TheOnlyFastCoder2)

</div>

---

## ⚡ QuarkHz — reactivity, scheduled for the browser

<div align="center">

**One reactive ecosystem. From a single signal to animated interfaces and interactive graphics.**

[**Explore the documentation**](https://quark-docs.vercel.app/) · [Examples & issue tracker](https://github.com/TheOnlyFastCoder2/quarkhz)

</div>

<img align="right" src="https://raw.githubusercontent.com/TheOnlyFastCoder2/TheOnlyFastCoder2/main/assets/gif/github.gif" alt="Animated developer illustration" width="160" />

QuarkHz is a TypeScript ecosystem that I develop and represent. It brings together fine-grained reactive state, frame-aware scheduling, React bindings, animation, asynchronous data, responsive behavior and internationalization. Its development also extends into graphics engines and server-rendered experiences.

The central idea is to track **which computations actually depend on a value** and coordinate their work with the browser's rendering cycle. Instead of treating every change as a reason to re-render an entire component, QuarkHz lets reactive bindings update the relevant parts of the interface.

<br clear="right" />

## 📦 QuarkHz packages

Install the core and add the modules you need.

| Package | Purpose | Installation |
| :--- | :--- | :--- |
| [`@quarkhz/core`](https://www.npmjs.com/package/@quarkhz/core) | Signals, effects, computed values and frame scheduling | `npm i @quarkhz/core` |
| [`@quarkhz/react`](https://www.npmjs.com/package/@quarkhz/react) | Fine-grained React bindings, control flow and reactive UI | `npm i @quarkhz/react` |
| [`@quarkhz/query`](https://www.npmjs.com/package/@quarkhz/query) | Reactive queries, mutations and hydration | `npm i @quarkhz/query` |
| [`@quarkhz/react-motion`](https://www.npmjs.com/package/@quarkhz/react-motion) | Springs, tweens, variants and animated UI components | `npm i @quarkhz/react-motion` |
| [`@quarkhz/bp`](https://www.npmjs.com/package/@quarkhz/bp) | Signal-based responsive breakpoints | `npm i @quarkhz/bp` |
| [`@quarkhz/i18n`](https://www.npmjs.com/package/@quarkhz/i18n) | Reactive translation bindings | `npm i @quarkhz/i18n` |
| [`@quarkhz/astro`](https://www.npmjs.com/package/@quarkhz/astro) | Request-scoped reactive stores, island hydration and server-side prefetch | `npm i @quarkhz/astro` |

### Get started

```bash
npm i @quarkhz/core
# Optional modules:
npm i @quarkhz/react
npm i @quarkhz/query
npm i @quarkhz/react-motion
npm i @quarkhz/bp
npm i @quarkhz/i18n
npm i @quarkhz/astro
```

The optional packages share the core as a peer dependency. Install only the modules your project needs. For React Motion, install the React bindings as well. For the Astro integration with React islands, use `npm i @quarkhz/astro @quarkhz/core @quarkhz/react @astrojs/react`.

The Canvas engine is described below separately because it remains private.

### How the ecosystem fits together

```mermaid
flowchart TD
    C["Core — signals · computed · effects"]
    S["Frame scheduler — priorities · time budget"]
    R["React — DOM bindings · reactive UI"]
    Q["Query — async data · mutations"]
    B["BP — responsive signals"]
    I["i18n — reactive translations"]
    M["React Motion — springs · tweens · motion kit"]
    A["Astro — scoped state · hydration"]
    G["Canvas — 2D / WebGL / 3D (in development)"]
    C --> S
    S --> R
    C --> Q
    C --> B
    C --> I
    R --> M
    R --> A
    C --> A
    C --> G
    R --> G
    classDef core fill:#4338ca,stroke:#818cf8,color:#fff
    classDef ui fill:#0e7490,stroke:#67e8f9,color:#fff
    class C,S core
    class R,M ui
```

*Conceptual overview of the ecosystem, not an exhaustive package dependency graph.*

### 01 · Reactive core & frame scheduler

| Capability | What it does |
| :--- | :--- |
| Fine-grained signals | Track reads and notify dependent computations when values change. |
| Computed values & effects | Derive state and react to changes without manually wiring subscriptions. |
| Frame scheduling | Organize work into **read → update → commit → write** phases. |
| Priority queues | Allocate frame time to high, normal and low-priority work. |
| Adaptive cadence | Reduce the frequency of work explicitly marked degradable or heavy when the frame budget is exceeded. |
| Idle behavior | Stop the animation-frame pulse when there is no pending work. |
| State utilities | Batch updates, untracked reads, synchronous flushing, error handling, write recording and rollback. |
| Reactive collections | Track changes at field level with `SignalMap`. |

```ts
import { signal, computed, effect } from '@quarkhz/core';

const price = signal(100);
const quantity = signal(3);

const total = computed(() => price.v * quantity.v);

effect(() => console.log(total.v)); // 300

price.v = 120; // 360
```

### 02 · React, without unnecessary component re-renders

The `sg.*` bindings connect reactive values directly to DOM elements. A text or style binding can change without asking the surrounding component to render again for that signal update.

```tsx
import { signal } from '@quarkhz/core';
import { sg } from '@quarkhz/react';

const count = signal(0);

export function Counter() {
  return (
    <>
      <sg.span text={() => `Count: ${count.v}`} />
      <button onClick={() => count.v++}>Increment</button>
    </>
  );
}
```

This is particularly useful for frequently changing UI values, animated interfaces and reactive widgets. React itself remains responsible for its ordinary component lifecycle and rendering.

### 03 · Motion & interactive experiences

QuarkHz Motion connects animation drivers to the same reactive graph:

- Springs, tweens and variants, with retargeting during an animation.
- Scroll visibility, pointer tracking, dragging and SVG-space interactions.
- Choreographed sequences, staggering and transitions between views.
- Animated text, menus, galleries, cards and other reusable interface components.
- A separate GPU-oriented motion entry for canvas-backed visual effects, requiring the Canvas engine.

```tsx
import { sg } from '@quarkhz/react';
import { bindMotion, spring, tween } from '@quarkhz/react-motion';

const reveal = bindMotion({
  inView: { amount: 0.4 },
  opacity: tween(0, { durationMS: 280, easing: 'easeOut' }),
  y: spring(34, { stiffness: 180, damping: 22 }),
  variants: {
    active: { opacity: 1, y: 0 },
  },
});

<sg.div {...reveal}>Hello, QuarkHz!</sg.div>;
```

### Beyond traditional UI

<table>
<tr>
<td width="50%" valign="top">

**Canvas & graphics**

A signal-native rendering engine under development, with:

- 2D scene graphs and dirty-region rendering
- Canvas-based layout and input
- WebGL2 batching, materials and shaders
- Camera, game-world and collision primitives
- 3D graphics and experimental rendering pipelines

The Canvas package is currently private and is not advertised as a public npm release.

</td>
<td width="50%" valign="top">

**[Astro integration](https://www.npmjs.com/package/@quarkhz/astro)**

An integration designed to bring reactive state to server-rendered and island-based applications:

- Request-scoped stores on the server
- A serialized state snapshot delivered before hydration
- Shared state across browser islands
- Server-side data prefetch
- Reconstructed derived values on the client

This work explores how fine-grained reactivity can coexist with SSR and selective hydration.

</td>
</tr>
</table>

### Performance as an engineering discipline

I focus on reducing unnecessary work instead of optimizing blindly: dependency tracking, batching, priority scheduling, avoiding avoidable DOM writes, and tracking invalidation in graphics pipelines.

QuarkHz is evaluated against reactive-graph workloads and its own scheduler benchmarks. Benchmarks are workload-dependent; small synchronous graphs do not necessarily benefit from a frame scheduler, and the scheduler itself introduces overhead. I treat these comparisons as engineering evidence, not a universal speed claim.

> The development source of QuarkHz is private. Published packages contain built JavaScript and TypeScript declarations under Apache-2.0. The public repository is for documentation, examples and feedback.

[Documentation](https://quark-docs.vercel.app/) · [Public repository](https://github.com/TheOnlyFastCoder2/quarkhz) · [Report an issue](https://github.com/TheOnlyFastCoder2/quarkhz/issues)

---

## 🎮 Personal projects

### 🗺️ Hikers — design the map, then play it

A personal turn-based browser game built with Svelte and TypeScript. It combines an interactive map editor with configurable game rooms and gameplay driven by player turns.

[**Play the demo**](https://hikers-bay.vercel.app/) · [Source code](https://github.com/TheOnlyFastCoder2/Hikers)

<img src="https://github.com/user-attachments/assets/a07730f4-82fd-432e-af70-e585bf40fa2f" width="100%" alt="Hikers game interface" />

| Map editor | Game rooms |
| :--- | :--- |
| Create custom tile-based maps, add weapons, traps and bonuses, edit tile inventories, and save maps. | Load maps into configurable rooms, move in turns, collect items, encounter hazards and compete against opponents. |

<table>
<tr>
<td width="50%" valign="top"><strong>Map construction</strong><br/><img width="100%" alt="Hikers map constructor demonstration" src="https://raw.githubusercontent.com/TheOnlyFastCoder2/Hikers/main/assets/gif/Hikers_constructor.gif" /></td>
<td width="50%" valign="top"><strong>Gameplay</strong><br/><img width="100%" alt="Hikers game room demonstration" src="https://raw.githubusercontent.com/TheOnlyFastCoder2/Hikers/main/assets/gif/Hikers_room.gif" /></td>
</tr>
</table>

**Stack:** Svelte · TypeScript · Vite · Sass

### 🐍 Snake

A personal browser game based on the classic Snake mechanics.

[**Explore the source code**](https://github.com/TheOnlyFastCoder2/Snake)

---

## 💻 Technologies & engineering interests

**TypeScript · React · Svelte · HTML · CSS · WebGL · Git · Vite · Bun**

| Area | What I enjoy working on |
| :--- | :--- |
| Frontend engineering | Interactive components, responsive interfaces and thoughtful application architecture. |
| Reactive systems | Dependency graphs, state modeling, subscriptions and scheduling. |
| Developer experience | Type-safe APIs, reusable abstractions, documentation and package publishing. |
| Graphics & animation | Canvas, WebGL, animation pipelines and real-time interactions. |
| Performance | Measuring bottlenecks, reducing unnecessary updates and understanding browser rendering. |

---

## 🤝 Let's connect

I'm open to **remote Frontend Developer opportunities** and conversations about React, TypeScript, reactive systems and frontend architecture.

- **Location:** Bishkek, Kyrgyzstan (UTC+6)
- **Contact:** [@qtpy53 on Telegram](https://t.me/qtpy53)
- **QuarkHz:** [Documentation](https://quark-docs.vercel.app/) · [GitHub](https://github.com/TheOnlyFastCoder2/quarkhz)

<div align="center">

<img src="https://i.pinimg.com/originals/af/07/83/af078313d59ae6b98d663e219256a16a.gif" alt="" width="360" />

**Build thoughtfully. Measure carefully. Keep improving.**

</div>
