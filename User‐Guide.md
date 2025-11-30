# User Guide

Complete reference for all features in the Pinball Accuracy Memory Trainer.

## Table of Contents

- [Overview](#overview)
- [Setup Phase](#setup-phase)
- [Practice Phase](#practice-phase)
- [Final Recall Phase](#final-recall-phase)
- [Training Modes](#training-modes)
- [Understanding Drift](#understanding-drift)
- [Performance Metrics](#performance-metrics)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Data Management](#data-management)

---

## Overview

The trainer works in three phases:

1. **Setup** — Configure shots and flipper percentages
2. **Practice** — Test your recall with instant feedback
3. **Final Recall** — Complete memory test of all shots

The core concept: each shot on a pinball table has an optimal flipper position (expressed as a percentage) for both the left and right flippers. Your goal is to memorize these positions so thoroughly that recall becomes instinctive during competitive play.

---

## Setup Phase

### Loading Presets

1. Click **"+ Add Shot(s)"**
2. Choose from 39 pre-configured pinball tables:
   - **Williams/Bally Classics**: Medieval Madness, Twilight Zone, Addams Family, Attack from Mars
   - **Modern Stern**: Deadpool, Godzilla, Jurassic Park, JAWS
   - **80s Classics**: Eight Ball Deluxe, Flash Gordon, Centaur
3. Shots load with pre-configured percentages

### Creating Custom Shots

1. Click **"+ Add Shot(s)"** → Enter number of empty rows
2. Click on shot type chip to configure:
   - **Base Element**: Ramp, Orbit, Scoop, Spinner, Drops, Lane, Loop, etc. (20 options)
   - **Location Modifier**: Left, Right, Center, Upper, Lower, Side, Top, Bottom (8 options)
3. Enter flipper percentages (L% and R%)

### Shot Element Options

**Base Elements (20):**
Ramp, Standups, Orbit, Drops, Spinner, Scoop, Lane, Toy, Captive Ball, Saucer, Loop, Lock, VUK, Bumper, Deadend, Gate, Magnet, Rollover, Vari Target, Roto Target

**Location Modifiers (8):**
Left, Right, Center, Side, Top, Upper, Bottom, Lower

### Percentage Rules

| Rule | Description |
|------|-------------|
| **Range** | 5% to 95% in 5% increments |
| **NP (Not Possible)** | Value 0 — shot cannot be made from that flipper |
| **Left Flipper Order** | Must be strictly increasing (top to bottom) |
| **Right Flipper Order** | Must be strictly decreasing (top to bottom) |

The ordering constraint reflects pinball physics: shots closer to each flipper require different timing/angles.

### Reordering Shots

- **Drag and drop** rows to reorder
- Visual insertion indicator shows drop position
- Percentages auto-adjust to maintain ordering constraints

### Exporting/Importing Configurations

- **Export**: Click the upload icon (⬆) to save your configuration as JSON
- **Import**: Load previously exported configurations
- Share your custom setups with other players!

---

## Practice Phase

### Starting a Session

1. Configure training parameters (see below)
2. Click **"Start Session"** or press **Enter**
3. The app initializes hidden "truth" values based on your settings

### Training Parameters

| Parameter | Range | Description |
|-----------|-------|-------------|
| **Initial Random Steps** | 0-4 | How far hidden values deviate from your base percentages at start |
| **Drift Every N Attempts** | 1-20 | How often hidden values shift |
| **Drift Magnitude** | 0-10 | Maximum drift per shift (in 5% steps) |
| **Mode** | Manual/Random | Who selects the next shot |

### Making Guesses

1. Shot is highlighted on the playfield
2. Enter your percentage guess in the input field
3. Press **Enter** or click **Submit**
4. Receive instant feedback

### Feedback System

| Severity | Error | Color | Points |
|----------|-------|-------|--------|
| **Perfect** | 0% | Bright green | +10 |
| **Slight** | 5% | Dark green | +5 |
| **Fairly** | 10% | Yellow | +2 |
| **Very** | ≥15% | Red | +0 |

**Adjustment Bonus**: If you correctly adjust your guess in the right direction on a repeated shot, you earn bonus points.

### Visual Feedback

- **Playfield highlight** — Current shot glows on the arc
- **Direction indicator** — Shows if your guess was early (too low) or late (too high)
- **Flipper percentage line** — Visual marker on flipper showing the percentage

### Mental Model Display

Toggle **"Show Mental Model"** to see:
- Your evolving guess for each shot
- How your mental model updates after each attempt
- Comparison between your model and actual values

### Attempt History

Toggle **"Show Attempt History"** to see:
- All previous attempts in the session
- Shot name, flipper, guess, error, and points
- Capped at 200 entries for performance

---

## Final Recall Phase

### Starting Final Recall

1. Click **"End Session & Final Recall"**
2. All hidden values are locked (no more drift)
3. Enter percentages for every shot from memory

### Grading

1. Fill in all L% and R% values
2. Click **"Grade Final Recall"**
3. See your accuracy for each shot
4. Toggle **"Show Truth"** to compare against actual values

### Scoring

Your final score reflects:
- Total correct answers
- Average absolute error
- Consistency across all shots

---

## Training Modes

### Manual Mode

- **You choose** which shot/flipper to practice
- Click any shot on the playfield or in the list
- Good for focused practice on weak areas

### Random Mode

- **App randomly selects** shots
- Prevents bias toward favorite/easy shots
- Better simulation of game conditions
- Weighted selection ensures coverage of all shots

---

## Understanding Drift

Drift is the key mechanic that prevents rote memorization and builds adaptive recall.

### How Drift Works

1. **Base values** — Your configured percentages
2. **Hidden truth** — Actual values you're recalling (starts offset by Initial Random Steps)
3. **Drift bounds** — Each value can drift ±20% (4 steps) from base
4. **Drift trigger** — Every N attempts, values shift by up to Drift Magnitude steps
5. **Order preservation** — Drift maintains left-ascending/right-descending constraints

### Why Drift Matters

In real pinball:
- Flipper rubber wears and changes bounce characteristics
- Your own timing varies game to game
- Playfield conditions change

Drift simulates this variability, training you to:
- Stay within a reasonable range
- Adjust based on feedback
- Avoid over-reliance on exact memorization

### Drift Settings Guide

| Goal | Initial Steps | Drift Every | Drift Mag |
|------|---------------|-------------|-----------|
| **Beginner** | 1 | 6+ | 1 |
| **Intermediate** | 2 | 4 | 2 |
| **Advanced** | 3 | 3 | 3 |
| **Expert** | 4 | 2 | 4+ |

---

## Performance Metrics

During practice, track:

| Metric | Description |
|--------|-------------|
| **Total Points** | Cumulative score from all attempts |
| **Attempts** | Number of guesses made |
| **Avg Abs Error** | Average percentage error across attempts |
| **Perfect %** | Percentage of perfect (0 error) guesses |

---

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| **Enter** | Submit guess / Start session |
| **Escape** | Exit fullscreen mode |
| **Tab** | Navigate between inputs |

---

## Data Management

### Storage

All data is stored in your browser's localStorage:
- Shot configurations
- Training parameters
- Practice state and history
- UI preferences

### Clearing Data

To reset completely:
1. Open browser Developer Tools (F12)
2. Go to Application → Local Storage
3. Delete entries starting with `pinball_`

Or clear all browser data for the site.

### Privacy

- **No data is sent anywhere** — 100% client-side
- **No accounts or tracking** — Completely private
- **Your data stays on your device** — Export if you want backups

---

## Tips for Effective Training

1. **Start with tables you know** — Familiar machines help validate your baseline
2. **Use realistic percentages** — Base values on actual gameplay experience
3. **Practice daily** — 10-15 minutes beats occasional hour-long sessions
4. **Increase drift gradually** — Master low drift before adding challenge
5. **Review attempt history** — Identify patterns in your errors
6. **Use random mode** — Prevents over-practicing favorites
7. **Test yourself** — Regular final recall tests measure true retention

---

## Next Steps

- **[Preset Contribution Guide](Preset-Contribution-Guide)** — Add your favorite tables
- **[FAQ](FAQ)** — Common questions answered
- **[Technical Reference](Technical-Reference)** — Deep dive into algorithms