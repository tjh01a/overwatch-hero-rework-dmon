# Overwatch Hero Rework Plan · D.Mon

[简体中文](README.md) ｜ **English**

> **Unofficial · Fan-made**: a player-created game design concept, not official Blizzard content.
>
> `unofficial` `fan-made` `game-design` `overwatch` `hero-rework`

> 🔗 Other heroes in this series: [Roadhog](https://github.com/tjh01a/overwatch-hero-rework-roadhog), [Hudson](https://github.com/tjh01a/overwatch-hero-rework-hudson)

This repository holds the rework proposal for **D.Mon**, the Tank hero in Overwatch (Chinese & English).

---

## 1. Pain Points

> Organized in the order: first-person control UI → gameplay and mechanics.

### 1.1 First-Person Control UI Issues

> Evidence: in-game first-person screenshots (training range, idle state). The three points below are about model and animation presentation, not numbers.

![Annotated first-person control UI issues: the dark block at the top blocks the view, the left hand is always visible at the bottom-left, and the energy blade and sword-holding pose fill the right edge of the screen](images/evidence/evidence-fpv-ui-annotated-01.png)

#### Issue 1: The dark canopy piece at the top blocks the view

- **What happens**: while idling in first person, a dark mech-cockpit piece hangs down from the top center of the screen, sitting right over the main view area above the crosshair.
- **Comparison**: both D.Mon and D.Va are designed to be piloted from inside a mech cockpit; in D.Va's first-person view, the cockpit structure does not reach into the view or interfere with the screen.
- **Problem**: this dark block obstructs the view and interferes with aiming and spotting targets.

#### Issue 2: The left hand is always visible at the bottom-left while idle

- **What happens**: when not attacking or using an ability — in the idle state — D.Mon's left hand (mech gauntlet) stays visible in the bottom-left corner of the screen.
- **Comparison**: the general design for other Overwatch heroes is that the left hand is hidden from view when not attacking or using an ability; heroes that need left-hand motion only show it briefly while casting an ability or playing an attack animation.
- **Problem**: a left hand permanently on screen during idle looks very unnatural, and the animation quality is poor.

#### Issue 3: The right-hand sword pose looks odd — wrist plus the entire energy blade are on screen

- **What happens**: the right-hand sword pose does not match the normal sword-holding pose seen in the third-person animation; it looks more like the arm is turned inward, with the elbow tucked in — an odd feeling. Almost the entire right edge of the screen, top to bottom, is occupied by the green energy blade; the whole wrist plus the blade are inside the frame.
- **How it should look**: with a normal sword-holding pose, only the blade tip should enter the screen.
- **Problem**: the pose looks awkward, and the blade blocks the right side of the view.

**Comparison: same mech-cockpit first person**

| D.Va (mech-cockpit first person) | D.Mon (mech-cockpit first person) |
| --- | --- |
| ![D.Va first person: the cockpit does not block the center of the screen](images/evidence/evidence-fpv-dva-01.png) | ![D.Mon first person: dark block at top, left hand at bottom-left, energy blade at right](images/evidence/evidence-fpv-ui-01.png) |

### 1.2 Gameplay and Mechanics Pain Points

#### Issue 4: No vertical mobility — inconsistent with the mech-style identity, can't take high ground

- **What happens**: D.Mon's mech can only move along the ground and has no way to claim high ground.
- **Comparison**: for a mech hero, players generally expect D.Va-style omnidirectional flight; being stuck to the ground does not fit the mech-style design shared with D.Va.
- **Problem**: lacking vertical mobility, D.Mon cannot contest elevated positions, and the sense of space and pressure a mech should bring never shows.

#### Issue 5: Tankiness and ally protection fall short of D.Va, and there is no standout mechanic

- **What happens**: although D.Mon has plenty of armor and a right-click shield, players report that her actual tankiness and ability to protect teammates are still worse than D.Va's.
- **Consequence**: the hero has no memorable standout mechanic, so her strength is tied entirely to numbers — **high numbers mean a high win rate; once the numbers drop, the win rate drops with them**.

---

## 2. Rework Direction

> **In one sentence**: built around D.Mon's mobility and around getting the most out of both weapons — the **Fusion Repeater** and the **Plasma Saber** — the rework gives D.Mon a brand-new **energy mechanic**: energy replaces ammo, turning D.Mon into a tank hero whose player must manage her energy — mobile and agile.

### 2.1 Three Core Points

| Core point | What it means |
| --- | --- |
| **Mobility** | The rework builds on D.Mon's mobility and fixes the live problem of being stuck to the ground with no vertical mobility |
| **Both weapons must shine** | The gun (Fusion Repeater) and the Plasma Saber must not leave one of them useless — the rework gives both weapons room to perform |
| **A brand-new energy mechanic** | **Energy replaces ammo**: there is no traditional ammunition; the player must actively manage energy |

### 2.2 Reworked Identity

- A tank hero that **requires the player to manage energy**.
- Mobile and agile: power comes from energy management, positioning, and switching between the two weapons — not just from stacking armor and shields.

---

- Overwatch and all related characters, images, and trademarks are the property of Blizzard Entertainment.

*Author: tangjunhao*