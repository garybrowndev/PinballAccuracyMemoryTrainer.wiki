# Preset Contribution Guide

Help expand the trainer by adding shot configurations for your favorite pinball tables! This guide explains how to create and submit presets.

## Table of Contents

- [Overview](#overview)
- [Before You Start](#before-you-start)
- [Method 1: Using the App (Recommended)](#method-1-using-the-app-recommended)
- [Method 2: Manual JSON Creation](#method-2-manual-json-creation)
- [JSON Format Reference](#json-format-reference)
- [Submitting Your Preset](#submitting-your-preset)
- [Quality Guidelines](#quality-guidelines)
- [Currently Included Tables](#currently-included-tables)

---

## Overview

Presets are JSON files containing shot configurations for specific pinball machines. Each preset includes:
- Shot names (base element + location)
- Left flipper percentages
- Right flipper percentages
- Spatial positioning on the playfield

---

## Before You Start

### What You Need

1. **Knowledge of the table** — You should have played the machine enough to understand shot positions
2. **Understanding of flipper percentages** — How the percentage system maps to flipper positions
3. **The app running** — Either online or locally

### Understanding the Percentage System

| Percentage | Flipper Position |
|------------|------------------|
| 5-15% | Very tip of flipper |
| 20-35% | Outer third |
| 40-60% | Middle section |
| 65-80% | Inner third |
| 85-95% | Near base/post |
| 0 (NP) | Not possible from this flipper |

### Ordering Rules

- **Left flipper**: Values must be **strictly increasing** (5, 15, 25, 35...)
- **Right flipper**: Values must be **strictly decreasing** (95, 85, 75, 65...)
- This reflects how shots are arranged spatially on the playfield

---

## Method 1: Using the App (Recommended)

The easiest way to create a preset:

### Step 1: Build Your Configuration

1. Open the app: [Launch Trainer](https://garybrowndev.github.io/PinballAccuracyMemoryTrainer/)
2. Click **"+ Add Shot(s)"** and add empty rows
3. Configure each shot:
   - Click the shot type chip
   - Select base element (Ramp, Orbit, etc.)
   - Select location modifier (Left, Right, etc.)
4. Enter flipper percentages for each shot

### Step 2: Arrange Shots

- Drag and drop to reorder shots logically
- Arrange from top to bottom as they appear on the playfield
- Ensure percentages maintain ordering constraints

### Step 3: Export

1. Click the **export icon** (⬆) in the setup table header
2. Save the downloaded JSON file
3. Rename it following the naming convention (see below)

### Step 4: Submit

Create a Pull Request with your JSON file (see [Submitting Your Preset](#submitting-your-preset))

---

## Method 2: Manual JSON Creation

For advanced users comfortable with JSON:

### Step 1: Create JSON File

Create a new `.json` file with this structure:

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
    },
    {
      "id": 2,
      "base": "Ramp",
      "location": "Left",
      "type": "Left Ramp",
      "initL": 20,
      "initR": 85
    }
  ]
}
```

### Step 2: Validate

- Ensure left flipper values are strictly increasing
- Ensure right flipper values are strictly decreasing
- Use 0 for "Not Possible" shots
- All percentages must be multiples of 5

---

## JSON Format Reference

### File Structure

```json
{
  "name": "Display Name (Manufacturer Year)",
  "shots": [ /* array of shot objects */ ]
}
```

### Shot Object

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | number | Yes | Unique identifier (1, 2, 3...) |
| `base` | string | Yes | Base element name |
| `location` | string | No | Location modifier (can be empty) |
| `type` | string | Yes | Combined display name |
| `initL` | number | Yes | Left flipper % (0, 5, 10...95) |
| `initR` | number | Yes | Right flipper % (0, 5, 10...95) |

### Valid Base Elements

```
Ramp, Standups, Orbit, Drops, Spinner, Scoop, Lane, Toy, 
Captive Ball, Saucer, Loop, Lock, VUK, Bumper, Deadend, 
Gate, Magnet, Rollover, Vari Target, Roto Target
```

### Valid Location Modifiers

```
Left, Right, Center, Side, Top, Upper, Bottom, Lower
```

Or empty string for no modifier.

### File Naming Convention

```
table-name-manufacturer-year.json
```

Examples:
- `medieval-madness-williams-1997.json`
- `attack-from-mars-bally-1995.json`
- `deadpool-stern-2018.json`

Use lowercase, hyphens for spaces, no special characters.

---

## Submitting Your Preset

### Via Pull Request (Preferred)

1. **Fork** the repository
2. Add your JSON file to `public/presets/`
3. Update `public/presets/index.json` to include your table:
   ```json
   {
     "name": "Your Table Name",
     "file": "your-table-name-manufacturer-year.json"
   }
   ```
4. Create a **Pull Request** with:
   - Clear title: "Add [Table Name] preset"
   - Description of the machine
   - Note if percentages are based on personal experience or community consensus

### PR Checklist

- [ ] JSON file in `public/presets/` with correct naming
- [ ] Entry added to `public/presets/index.json`
- [ ] Left flipper values strictly increasing
- [ ] Right flipper values strictly decreasing
- [ ] All values are multiples of 5 (or 0 for NP)
- [ ] Shot names use valid base elements
- [ ] File validates as proper JSON

---

## Quality Guidelines

### Do

✅ Base percentages on actual gameplay experience  
✅ Include all major shots on the table  
✅ Use consistent naming (match existing presets' style)  
✅ Test your preset in the app before submitting  
✅ Order shots logically (as they appear on playfield)  

### Don't

❌ Guess percentages without playing the table  
❌ Include duplicate shots  
❌ Use non-standard element names  
❌ Submit untested configurations  
❌ Include shots that aren't meaningful for training  

### What Makes a Good Preset

1. **Accuracy** — Percentages reflect real flipper positions
2. **Completeness** — All trainable shots included
3. **Clarity** — Shot names are unambiguous
4. **Usefulness** — Focus on shots players actually need to practice

---

## Currently Included Tables

As of November 2025, the trainer includes 39 preset tables:

### Williams/Bally Classics
- Addams Family (1992)
- Attack from Mars (1995)
- Creature from the Black Lagoon (1992)
- Fish Tales (1992)
- Funhouse (1990)
- Getaway: High Speed II (1992)
- Indiana Jones (1993)
- Medieval Madness (1997)
- Monster Bash (1998)
- Star Trek: TNG (1993)
- Tales of the Arabian Nights (1996)
- Terminator 2 (1991)
- Theatre of Magic (1995)
- Twilight Zone (1993)
- White Water (1993)
- World Cup Soccer (1994)

### Modern Stern
- Deadpool (2018)
- Godzilla (2021)
- JAWS (2024)
- Jurassic Park (2019)
- Lord of the Rings (2003)
- Simpsons Pinball Party (2003)

### 80s Classics
- Blackout (1980)
- Centaur (1981)
- Cyclone (1988)
- Diner (1990)
- Eight Ball Deluxe (1981)
- Fathom (1981)
- Flash Gordon (1981)
- Harlem Globetrotters (1979)
- Sorcerer (1985)
- Star Gazer (1980)
- Stars (1978)
- Taxi (1988)

### Other
- Bram Stoker's Dracula (1993)
- Cactus Canyon (1998)
- Congo (1995)
- Scared Stiff (1996)

### Tables We'd Love to Add

- Metallica
- Iron Maiden
- Foo Fighters
- Avengers
- Spider-Man
- Ghostbusters
- The Mandalorian
- *Your favorite table!*

---

## Questions?

- **[Open a Discussion](https://github.com/garybrowndev/PinballAccuracyMemoryTrainer/discussions)** — Ask about preset creation
- **[Check Existing Presets](https://github.com/garybrowndev/PinballAccuracyMemoryTrainer/tree/master/public/presets)** — See examples

Thank you for contributing to the pinball community! 🎯