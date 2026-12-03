---
title: 'Linera Interpolatin (LERP)'
date: 2022-11-17T10:50:21+05:30
categories:
  - General
tags:
  - lerp
  - scales
  - range
  - math
---

# Understanding Lerp (and Its Inverse)

## The Problem

Imagine you have a range — it could represent color, temperature, speed, anything. You're asked to pick a value from that range. Simple enough on its own.

Now say you're asked to pick "a value that's 30% of the way between the lower and upper bounds." Suddenly the math depends on the specific range — its lower bound, its upper bound, its units. And if you need to repeat this across many different ranges (pixels, degrees, RGB values...), you end up writing custom math for each one, and none of it is reusable.

Animations make the problem obvious. A fade-in needs opacity to go from 0 to 1. A slide-in needs position to go from, say, 0px to 400px. A spin needs rotation to go from 0° to 360°. Each has a different scale, so if you animate them independently, keeping them in sync becomes fragile — you might end up with position reaching 80% while opacity is only at 60%, and the motion feels mismatched.

## The Idea: Normalize to 0–1

The fix is to separate *how far along something is* from *what it actually represents*. You calculate a single progress value between 0 and 1, and only at the end do you map that progress onto the real range you care about.

This has a few real advantages:

- **Intuitive** — 0 to 1 is just 0% to 100%, a natural mental model for "how far along" something is.
- **Universal** — the same 0–1 value can drive pixels, degrees, milliseconds, RGB channels, health points, anything. One piece of logic, reused everywhere.
- **Synchronized animation** — if every property (opacity, position, rotation) is driven by the same 0–1 progress, they move in lockstep automatically, with no separate step sizes to keep in sync.
- **Scale independence** — you can change the underlying range later (animate from 200px to 800px instead of 0px to 400px) without touching any of your progress logic; only the final mapping step changes.

This technique is called **lerp** — linear interpolation.

## The Formula

Given a range from `start` to `end`, and a factor `t` between 0 and 1:

```
result = start + (end - start) * t
```

- `t = 0` → result = `start`
- `t = 1` → result = `end`
- `t = 0.5` → exact midpoint

**In one line:** *`t` is "how far along" (0 to 1), and lerp unpacks it onto any range you give it.*

## Lerp vs. Inverse Lerp

These are two sides of the same coin:

- **Lerp** answers: *"Given a proportion, where does that land between two bounds?"* (progress → value)
- **Inverse lerp** answers: *"Where does this value sit, proportionally, between two bounds?"* (value → progress)

Inverse lerp formula, given a value within `[start, end]`:

```
t = (value - start) / (end - start)
```

Used together, the two let you **remap** a value straight from one range into another: inverse-lerp out of the source range to get `t`, then lerp into the target range.

## Use Cases

### 1. Input mapping

Say a slider spans 50px to 400px, and the user clicks at 150px. You want that click position to set the computer's volume.

```
t = (150 - 50) / (400 - 50) ≈ 0.286
```

So volume should be set to roughly 28.6%.

### 2. Games

- **Health bars** — `t = currentHP / maxHP`, then use `t` to set the width (or color) of the bar.
- **Distance-based effects** — say a thrown ball makes a sound whose volume depends on how far it has travelled. Inverse-lerp the distance covered between the throw point and the max range to get `t`, then lerp that into a volume range.

### 3. Data visualization

For a temperature heatmap, where the lowest value should render blue and the highest red: inverse-lerp each temperature reading between the dataset's min and max to get `t`, then lerp `t` into a color range (blue → red).

### 4. Sensor calibration

A temperature sensor might output a raw ADC value (say, 0–1023) that needs converting into actual degrees Celsius. Inverse-lerp the raw reading between the sensor's known min/max ADC values to get `t`, then lerp `t` into the real temperature range.

## Takeaway

Lerp and inverse lerp are two halves of a simple but powerful pattern: compress any range into a universal 0–1 "progress" value, then unpack that value into whatever range you actually need. It's why a single animation curve can drive position, opacity, and rotation in sync, and why the same math underlies sliders, health bars, heatmaps, and sensor calibration alike.
