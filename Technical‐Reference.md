# Technical Reference

Deep dive into the architecture, algorithms, and data formats for developers and contributors.

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Tech Stack](#tech-stack)
- [State Model](#state-model)
- [LocalStorage Schema](#localstorage-schema)
- [Key Algorithms](#key-algorithms)
- [Preset JSON Format](#preset-json-format)
- [Build System](#build-system)
- [Testing](#testing)
- [Performance Considerations](#performance-considerations)

---

## Architecture Overview

The app follows a **single-file architecture** — all application logic resides in `src/app.jsx` (~5000 lines). This is intentional:

- **Tight coupling** of helpers, state, and UI enables efficient development
- **No prop drilling explosion** — derived values via `useMemo`
- **Minimal dependencies** — only React, ReactDOM, and Tailwind CSS
- **Easy to understand** — everything in one place

### Key Design Principles

1. **Client-only** — No backend, no network requests
2. **Offline-first** — All data in localStorage
3. **Deterministic** — Percentage snapping and ordering enforced at all mutation points
4. **Minimal side effects** — All listeners cleaned up in `useEffect` returns

---

## Tech Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| **React** | 19.x | UI framework (functional components + hooks) |
| **Vite** | 7.x | Build tool with HMR |
| **Tailwind CSS** | 4.x | Utility-first styling |
| **Vitest** | 4.x | Unit testing |
| **Playwright** | Latest | E2E testing |
| **ESLint** | 9.x | Code quality (80+ rules) |

### No External State Libraries

State is managed with React's built-in hooks:
- `useState` for local state
- `useMemo` for derived/computed values
- Custom `useLocalStorage` hook for persistence

---

## State Model

State is organized by concern:

### Shot Definition
```javascript
rows: [
  {
    id: number,        // Unique identifier (auto-generated)
    base: string,      // Base element ("Ramp", "Orbit", etc.)
    location: string,  // Location modifier ("Left", "Right", etc.)
    type: string,      // Combined display name
    initL: number,     // Left flipper % (0, 5, 10...95)
    initR: number,     // Right flipper % (0, 5, 10...95)
    x: number,         // X position on playfield (0-100)
    y: number          // Y position on playfield (0-100)
  }
]
```

### Session / Truth State
```javascript
initialized: boolean      // Whether session has started
hiddenL: number[]         // Hidden truth values for left flipper
hiddenR: number[]         // Hidden truth values for right flipper
baseL: number[]           // Base values (for drift bounds)
baseR: number[]           // Base values (for drift bounds)
orderAscL: number[]       // Ordering reference for left
orderAscR: number[]       // Ordering reference for right
```

### Mental Model & Recall
```javascript
mentalL: number[]         // User's evolving guesses (left)
mentalR: number[]         // User's evolving guesses (right)
finalRecallL: number[]    // Final recall entries (left)
finalRecallR: number[]    // Final recall entries (right)
finalPhase: boolean       // Whether in final recall phase
```

### Attempts & Feedback
```javascript
attempts: [
  {
    shotIdx: number,      // Which shot
    side: 'L' | 'R',      // Which flipper
    guess: number,        // User's guess
    truth: number,        // Hidden truth at time of guess
    delta: number,        // Signed error (guess - truth)
    absDelta: number,     // Absolute error
    severity: string,     // 'perfect' | 'slight' | 'fairly' | 'very'
    points: number,       // Points earned
    adjustment: string    // Adjustment quality
  }
]
attemptCount: number      // Total attempts in session
```

### UI State
```javascript
mode: 'manual' | 'random'
selectedIdx: number | null
selectedSide: 'L' | 'R' | null
showMentalModel: boolean
showAttemptHistory: boolean
showFeedbackPanel: boolean
showTruth: boolean
playfieldFullscreen: boolean
fullscreenScale: number
darkMode: boolean
```

### Parameters
```javascript
driftEvery: number        // Drift frequency (attempts)
driftMag: number          // Drift magnitude (steps)
initRandSteps: number     // Initial randomization (steps)
```

---

## LocalStorage Schema

All keys are prefixed with `pinball_` and suffixed with version (`_v1`):

| Key | Type | Description |
|-----|------|-------------|
| `pinball_rows_v1` | JSON | Shot configurations array |
| `pinball_driftEvery_v1` | number | Drift frequency |
| `pinball_driftMag_v1` | number | Drift magnitude |
| `pinball_initRandSteps_v1` | number | Initial random steps |
| `pinball_mode_v1` | string | Training mode |
| `pinball_darkMode_v1` | boolean | Dark mode preference |
| `pinball_initialized_v1` | boolean | Session state |
| `pinball_hiddenL_v1` | JSON | Hidden truth (left) |
| `pinball_hiddenR_v1` | JSON | Hidden truth (right) |
| `pinball_attempts_v1` | JSON | Attempt history |
| `pinball_mentalL_v1` | JSON | Mental model (left) |
| `pinball_mentalR_v1` | JSON | Mental model (right) |

### Migration Strategy

When schema changes:
1. Detect missing fields on load
2. Fill with sensible defaults
3. Only increment version suffix for breaking changes
4. Optionally read prior version keys for migration

---

## Key Algorithms

### Percentage Snapping

All values snap to 5% increments:

```javascript
function snap5(v) {
  return Math.min(100, Math.max(0, Math.round(v / 5) * 5));
}
```

Valid values: `0, 5, 10, 15, 20, ... 90, 95`

- `0` = Not Possible (NP)
- `5-95` = Valid flipper positions

### Ordering Constraints

**Left flipper**: Strictly increasing (index 0 < index 1 < ...)
**Right flipper**: Strictly decreasing (index 0 > index 1 > ...)

Enforced via bounded isotonic regression:

```javascript
// Simplified concept
function enforceLeftOrder(values) {
  // Each value must be > previous value
  // Adjust minimally to satisfy constraints
  // Respect bounds (base ± maxDrift)
}
```

### Drift Algorithm

```javascript
function applyDrift(currentValues, baseValues, magnitude, ordering) {
  // 1. For each value, calculate allowed drift range
  //    - Min: base - (maxSteps * 5)
  //    - Max: base + (maxSteps * 5)
  
  // 2. Randomly shift by up to 'magnitude' steps
  //    - Direction: random
  //    - Amount: random 1 to magnitude
  
  // 3. Apply isotonic regression to maintain ordering
  
  // 4. Clamp to valid range (5-95, or 0 for NP)
  
  return adjustedValues;
}
```

**Drift bounds**: Each value can drift ±20% (4 steps) from its base value.

### Scoring

```javascript
function calculateScore(absDelta) {
  if (absDelta === 0) return { severity: 'perfect', points: 10 };
  if (absDelta === 5) return { severity: 'slight', points: 5 };
  if (absDelta === 10) return { severity: 'fairly', points: 2 };
  return { severity: 'very', points: 0 };
}
```

### Random Shot Selection

In Random mode, shots are selected with weighted probability to ensure coverage:

```javascript
function selectRandomShot(rows, recentAttempts) {
  // Weight shots by how recently they were practiced
  // Less recent = higher weight
  // Ensures all shots get coverage
}
```

---

## Preset JSON Format

### File Structure

```json
{
  "name": "Table Name (Manufacturer Year)",
  "shots": [
    {
      "id": 1,
      "base": "Left Orbit",
      "location": "",
      "type": "Left Orbit",
      "initL": 10,
      "initR": 95
    }
  ]
}
```

### Validation Rules

1. `id` must be unique within the file
2. `base` must be a valid element name
3. `location` can be empty or valid modifier
4. `type` should equal `location + " " + base` (trimmed)
5. `initL` must be strictly increasing across shots
6. `initR` must be strictly decreasing across shots
7. All percentages must be multiples of 5
8. `0` is valid (means "Not Possible")

### Index File

`public/presets/index.json`:

```json
[
  { "name": "Addams Family (Bally 1992)", "file": "addams-family-bally-the-1992.json" },
  { "name": "Attack from Mars (Bally 1995)", "file": "attack-from-mars-bally-1995.json" }
]
```

---

## Build System

### Development

```bash
npm run dev          # Start Vite dev server (port 5173)
```

Features:
- Hot Module Replacement (HMR)
- Source maps enabled
- Fast refresh for React

### Production Build

```bash
npm run build        # Output to dist/
npm run preview      # Preview production build
```

### Standalone Build

```bash
npm run build:standalone
```

Creates `pinball-trainer-standalone.html` with:
- All JavaScript inlined
- All CSS inlined
- All images embedded as base64 data URIs
- All presets embedded
- Zero external dependencies

Build script: `config/build-standalone-complete.js`

### Build Pipeline

1. Run ESLint (must pass with 0 warnings)
2. Run Vitest unit tests
3. Run Playwright E2E tests
4. Execute Vite build
5. Post-process for standalone (if applicable)

---

## Testing

### Unit Tests (Vitest)

Location: `tests/vitest/`

```bash
npm run test         # Watch mode
npm run test:run     # Single run
npm run test:ui      # Interactive UI
npm run test:coverage # With coverage report
```

Test targets:
- Pure helper functions (snap5, clamp, ordering)
- Component rendering smoke tests
- State logic validation

### E2E Tests (Playwright)

Location: `tests/e2e/`

```bash
npm run test:e2e         # Headless
npm run test:e2e:ui      # Interactive UI
npm run test:e2e:headed  # Visible browser
npm run test:e2e:debug   # Debug mode
```

Test scenarios:
- Full user workflows (setup → practice → recall)
- Preset loading
- Export/import
- UI interactions

### CI/CD Integration

Tests run automatically:
- On every push to `master`
- On every pull request
- Before standalone builds
- Before deployments

---

## Performance Considerations

### Current Optimizations

1. **Attempt history capped at 200** — Prevents unbounded growth
2. **`useMemo` for expensive calculations** — Drift, ordering, visual layout
3. **Single-file architecture** — No component splitting overhead
4. **Minimal dependencies** — Small bundle size

### Guidelines for Contributors

- **Measure before optimizing** — Use browser Performance Profiler
- **Prefer `useMemo`** — For derived data with stable dependencies
- **Avoid new dependencies** — Each adds bundle weight
- **Keep row counts reasonable** — Design assumes <50 shots per table

### Memory Management

- Clean up all event listeners in `useEffect` returns
- Avoid creating closures in render loops
- Check for detached listeners after fullscreen toggling

---

## File Structure

```
├── public/
│   ├── images/elements/     # Shot element tiles (WebP)
│   └── presets/             # 39 preset JSON files + index.json
├── src/
│   ├── app.jsx              # Main application (~5000 lines)
│   ├── app.css              # Component styles
│   ├── main.jsx             # React entry point
│   └── index.css            # Global styles + Tailwind
├── config/
│   ├── build-standalone-complete.js
│   ├── eslint.config.js
│   ├── vite.config.js
│   └── playwright.config.js
├── tests/
│   ├── e2e/                 # Playwright tests
│   └── vitest/              # Unit tests
└── .github/
    ├── workflows/           # CI/CD pipelines
    └── copilot-instructions.md  # AI development guidelines
```

---

## Contributing Code

See the [AI/Copilot Instructions](https://github.com/garybrowndev/PinballAccuracyMemoryTrainer/blob/master/.github/copilot-instructions.md) for detailed guidelines on:

- Architectural principles
- State model documentation
- Coding conventions
- Anti-patterns to avoid
- PR checklist

---

## API Reference

The app doesn't have a public API (it's client-only), but key internal functions:

| Function | Purpose |
|----------|---------|
| `snap5(v)` | Round to nearest 5% |
| `clamp(v, lo, hi)` | Bound value to range |
| `buildType(base, location)` | Combine shot name parts |
| `computeAllowedRange(idx, side, values)` | Get valid % range for position |
| `isotonicWithBounds(values, bounds, ascending)` | Enforce ordering |
| `useLocalStorage(key, initial)` | Persistent state hook |

---

*For questions about internals, open a [Discussion](https://github.com/garybrowndev/PinballAccuracyMemoryTrainer/discussions) or check the source code comments.*