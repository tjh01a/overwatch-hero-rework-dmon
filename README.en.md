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

> **In one sentence**: built around D.Mon's mobility and around getting the most out of both weapons — the **Plasma Saber** and the **hand cannon** (reusing the live "Fusion Repeater") — the rework gives D.Mon a brand-new **energy mechanic**: energy replaces ammo, turning D.Mon into a tank hero whose player must manage her energy — mobile and agile.

### 2.1 Three Core Points

| Core point | What it means |
| --- | --- |
| **Mobility** | The rework builds on D.Mon's mobility and fixes the live problem of being stuck to the ground with no vertical mobility |
| **Both weapons must shine** | Neither the Plasma Saber nor the hand cannon should leave the other useless — the rework gives both weapons room to perform |
| **A brand-new energy mechanic** | **Energy replaces ammo**: there is no traditional ammunition; the player must actively manage energy |

### 2.2 Reworked Identity

- A tank hero that **requires the player to manage energy**.
- Mobile and agile: power comes from energy management, positioning, and switching between the two weapons — not just from stacking armor and shields.

---

## 3. Rework Proposal (with Concept Image)

### 3.1 Kit Comparison (Live → Reworked)

| Live kit (in-game panel) | Reworked kit (concept image) |
| --- | --- |
| ![Live: D.Mon hero info panel](images/evidence/evidence-kit-panel-01.png) | ![Reworked: D.Mon reworked kit concept image](images/demo/demo-rework-kit-overview-01.png) |

> Left: the live in-game hero info panel. Right: the concept image of the reworked kit.

### 3.2 Change Summary

| Item | Live | After rework |
| --- | --- | --- |
| **LMB (primary fire)** | Portable Fusion Repeater (heavy machine gun, 40 ammo) | **Plasma Saber** (uses the live Plasma Saber); hitting enemies charges the hand cannon (each hit restores the energy of 5 shots); while holding the shield, LMB becomes "Surging Strike" |
| **RMB (secondary fire)** | Power Barrier (hold RMB to deploy an energy barrier) | **Hand cannon** (working name; reuses the live "Fusion Repeater (E)" firing): raises the left hand to fire plasma bullets, consuming energy; auto-recovers 1 s after stopping; emptying energy triggers a 5 s recharge; releasing RMB cancels fire and starts a recovery |
| **E (hold)** | Fusion Repeater (activate rapid-fire machine gun) | **Power Barrier** (moved from RMB to E): animation unchanged; hold E to raise, release to lower; 650 shield health; recovers automatically after lowering; breaks into cooldown — same mechanics and values as live, no energy involved |
| **LMB while shielding** | Surging Strike | **Surging Strike**: dash forward to damage enemies and knock them back; same mechanics and cooldown as live |
| **Left Shift** | Propulsors: consume fuel to surge in any horizontal direction | Keeps all live mechanics and values; **adds a high jump**, and holding Space during the high jump **flies a short distance diagonally along the take-off direction**; cannot change direction freely in the air; shares the same fuel tank with Propulsors and drops when fuel runs out |
| **Q (Ultimate)** | Limit Break: a sweeping slash in place, grants overhealth and amplifies damage taken by enemies | **Keeps the live effects** (sweeping slash, overhealth, amplified damage taken, etc.); "restore energy on ultimate hits" is not part of the ultimate itself and is provided by the new minor perk "Energy Surge" |
| **Passives** | Eject!, Call Mech, role: Tank | Unchanged |
| **Perks** | Minor: Beast Within, MEKA Mobility; Major: Overstrike, Focused Fusion | Minor: Beast Within, **Energy Surge (new)**; Major: **MEKA Mobility (moved up from minor)**, Focused Fusion; **Overstrike removed** |

### 3.3 Key Bindings at a Glance

| Input | Ability |
| --- | --- |
| **LMB** | Plasma Saber (Surging Strike while shielding) |
| **RMB** | Hand cannon (hold to fire, consumes energy) |
| **E (hold)** | Power Barrier |
| **Left Shift** | Propulsors (live horizontal dash + high jump + hold Space during the high jump for diagonal flight) |
| **Q** | Limit Break |

### 3.4 Ability-by-Ability Details

#### ① Plasma Saber (LMB)

- **Live**: Fast energy melee weapon.
- **After rework**: keeps the live Plasma Saber as the **LMB primary attack**.
- **Hit charging**: each Plasma Saber hit on an enemy fills **5 shots' worth** of hand cannon energy (about 20 energy, provisional).
- **While shielding**: while holding E with Power Barrier up, LMB triggers the live "Surging Strike" instead.

#### ② Hand Cannon (RMB, working name)

- **Live**: corresponds to the live ability "Fusion Repeater (E)" — activates a rapid-fire machine gun.
- **After rework**:
  - **Animation**: hold RMB to raise the left hand and fire a continuous stream of plasma bullets; release RMB to cancel fire and lower the left hand.
  - **Firing mode**: reuses the live "Fusion Repeater (E)" firing, but it is no longer a countdown + cooldown ability — it is **driven by energy**: as long as you have energy you can keep firing.
  - **Energy cost**: each shot consumes energy; by default 100 energy fires **25 shots** in one go (provisional, about 4 energy per shot).
  - **Auto-recovery**: **1 second** after you stop firing, energy starts regenerating automatically (like auto-reloading bullets, about 20 energy per second provisional).
  - **Empty = recharge**: holding fire until energy hits **0** → enters a **5-second recharge** (0 → 100); you can fire again only when full. **As long as even 1 energy remains, no lockout is triggered.**
  - **Recovery**: releasing RMB starts a recovery — the left hand must be lowered before the LMB Plasma Saber can swing again.
  - **Mutual exclusion**: LMB and RMB cannot be used at the same time; you cannot swing the Plasma Saber while firing the hand cannon.
- **Ability description (in-game panel style)**: Raises the left hand to fire a continuous stream of plasma bullets; firing consumes energy. Energy recovers automatically after you stop firing; if energy is fully depleted, you must wait for it to refill before firing again. Plasma Saber hits charge energy; the Plasma Saber cannot be used while firing.

#### ③ Power Barrier (E, hold)

- **Live**: right-click ability — hold RMB to deploy a frontal energy barrier.
- **After rework**:
  - Moved from **RMB** to **E**; animation unchanged.
  - Hold E to raise the shield, release E to lower it — same handling as the live right-click shield.
  - **650 shield health**, same value as live; **no energy mechanic involved**.
  - The shield recovers automatically after lowering; when broken it goes on cooldown — the same as live.
  - While shielding, LMB can chain into the live "Surging Strike".

#### ④ Surging Strike (LMB while shielding)

- **Live**: after deploying Power Barrier, dash forward to damage enemies and knock them back.
- **After rework**: same as live — first raise Power Barrier (E), then press LMB to dash forward, damage and knock back enemies; **mechanics and cooldown are identical to live**.

#### ⑤ Propulsors (Left Shift)

- **Live**: consume fuel to surge in any horizontal direction (tags: Energy / Evade / Mobility; cooldown 1 s; +70% move speed; energy cost 30%/s, recovery 23%/s, 1 s recovery delay; knockback 6.4 m/s; speed burst 15%–155% for 0.28 s).
- **After rework**:
  - **Keeps all live mechanics and values.**
  - **New: high jump** — while holding Shift with the move-speed bonus, jumping becomes a high jump.
  - **New: short aerial flight** — holding Space during the high jump flies the mech an extra distance along the take-off direction (e.g. a forward high jump + holding Space extends forward and upward diagonally).
  - **No free steering in the air**: direction is locked during the flight; D.Mon cannot turn or hover freely in mid-air like D.Va — she can reach high ground, but it is not omnidirectional free flight.
  - **Shared fuel**: the high jump and aerial flight share the same fuel tank with Propulsors; when fuel runs out, the mech drops.

#### ⑥ Limit Break (Q, Ultimate)

- **Live**: unleashes a sweeping slash that grants self overhealth and amplifies damage taken by enemies (damage 125 / deployables 187.5; range 20 m; +50% damage taken for 5 s; overhealth 250 base + 50 per enemy hit, 3 s decay delay; enemy move speed −50%–0% decaying over 2.5 s).
- **After rework**: keeps the live effects; "restore fuel and hand cannon energy based on the number of enemies hit" is not part of the ultimate itself and is provided by the new minor perk "Energy Surge".

#### ⑦ What Stays Unchanged

- Passives "Eject!", "Call Mech", and "role: Tank" stay unchanged.
- Perks "Beast Within" and "Focused Fusion" keep their effects.

### 3.5 Energy Mechanic (Provisional Numbers)

- **Energy replaces ammo**: the rework introduces "energy", currently consumed by the right-click hand cannon; Power Barrier keeps the live shield mechanic (no energy), and Propulsors keep the live fuel.
- **Energy cap**: **100 energy** by default (numbers in this section are provisional placeholders and may be adjusted later).
- **Energy cost**: each hand cannon shot consumes energy; a full 100 energy fires **25 shots** in one go (about 4 energy per shot).
- **Energy recovery**:
  - **Auto-recovery after stopping fire**: **1 second** after you stop firing, energy starts regenerating automatically (like auto-reloading bullets, about 20 energy per second provisional).
  - **Plasma Saber hits charge energy**: each left-click Plasma Saber hit restores **5 shots' worth** of energy (about 20 energy).
- **Empty = recharge lockout (Orisa-style overheat mechanic)**:
  - Holding the hand cannon without releasing until energy drops from 100 all the way to 0 → enters a **5-second recharge**: energy fills from 0 to 100 over 5 seconds, and you **cannot fire again until it is full**.
  - **As long as even 1 energy remains, no lockout is triggered.**
- **Mutual exclusion**: right-click hand cannon / left-click Plasma Saber / hold-E Power Barrier — only one of the three can be used at a time; while shielding, LMB can only chain into "Surging Strike"; the three can be used during Shift mobility (high jump, aerial flight) but remain mutually exclusive.

### 3.6 Perk Changes

| Level | Perk | Change | Effect |
| --- | --- | --- | --- |
| Minor (level 2) | Beast Within | Unchanged | Plasma Saber hits heal Power Barrier by 40 health |
| Minor (level 2) | **Energy Surge** | **New** | When Limit Break hits enemies, restores some fuel and hand cannon energy based on the number of enemies hit: +20% per enemy, linear, fully restored at 100% with 5 enemies hit |
| Major (level 3) | **MEKA Mobility** | **Moved up from minor** | While holding Power Barrier, Propulsors fuel cost is reduced by 30% |
| Major (level 3) | Focused Fusion | Unchanged | Fusion Repeater fires stronger shots with no spread at a slower rate |
| Major (level 3) | ~~Overstrike~~ | **Removed** | The old effect "Surging Strike gains 125% lifesteal" is removed |

---

## 4. Live Kit at a Glance

> From in-game hero info panel screenshots and gameplay footage.

![Live D.Mon hero info panel: hero and weapons, abilities, passives, ultimate, perks](images/evidence/evidence-kit-panel-01.png)

| Item | Live version |
| --- | --- |
| **Hero stats** | Health 675 (including armor); move speed 5.5; ammo 40; role: Tank |
| **Plasma Saber** | Fast energy melee weapon |
| **Portable Fusion Repeater** | Heavy machine gun |
| **Power Barrier** | Hold RMB to deploy a frontal energy barrier |
| **Propulsors (Left Shift)** | Consumes fuel to surge in any horizontal direction |
| **Fusion Repeater (E)** | Activates a rapid-fire machine gun |
| **Surging Strike** | After deploying Power Barrier, dash forward to damage enemies and knock them back |
| **Limit Break (Q)** | Unleashes a sweeping slash that grants self overhealth and amplifies damage taken by enemies |
| **Call Mech** | Reassembles the mech |
| **Passive · Eject!** | When the mech is destroyed, D.Mon ejects from it |
| **Minor Perk · Beast Within** | Plasma Saber hits heal Power Barrier by 40 health |
| **Minor Perk · MEKA Mobility** | While holding Power Barrier, Propulsors fuel cost is reduced by 30% |
| **Major Perk · Overstrike** | Surging Strike gains 125% lifesteal |
| **Major Perk · Focused Fusion** | Fusion Repeater fires stronger shots with no spread at a slower rate |

![Live D.Mon third-person gameplay: Plasma Saber and Power Barrier](images/evidence/evidence-gameplay-01.png)

![Live Fusion Repeater (E) gameplay: left hand raised for continuous fire](images/evidence/evidence-fusion-repeater-e-01.png)

![Live Plasma Saber swing gameplay: a sweeping green energy arc](images/evidence/evidence-plasma-saber-swing-01.png)

---

- Overwatch and all related characters, images, and trademarks are the property of Blizzard Entertainment.

*Author: tangjunhao*