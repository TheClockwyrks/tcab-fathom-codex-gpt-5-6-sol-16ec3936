# Fathom

Fathom is a complete browser-based bioluminescent maze chase. Graze plankton to descend while managing the light that betrays you, use sonar to hear around corners, and drop ink to blind sight-hunting predators.

## Run it

```bash
npm install
npm run dev
```

Build the static, base-path-safe production site with `npm run build`; output is written to `dist/`. Preview it with `npm run preview`.

## Controls

- Move: Arrow keys or W/A/S/D
- Sonar: Space
- Ink: Shift
- Pause: Esc or P
- Mute: M
- Menus: Up/Down and Enter/Space; Esc returns
- Debug overlay: backtick (`)

The game runs offline with no backend. A deterministic 120 Hz simulation and the documented `window.__fathom` API support automated scenarios and inspection.
