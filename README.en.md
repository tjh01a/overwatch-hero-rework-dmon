# Overwatch Hero Rework Plan · D.Mon

[简体中文](README.md) ｜ **English**

> **Unofficial · Fan-made**: a player-created game design concept, not official Blizzard content.
>
> `unofficial` `fan-made` `game-design` `overwatch` `hero-rework`

![Cover: Overwatch Hero Rework Plan · D.Mon](images/cover.png)

> 🔗 Other heroes in this series: [Roadhog](https://github.com/tjh01a/overwatch-hero-rework-roadhog), [Hudson](https://github.com/tjh01a/overwatch-hero-rework-hudson)

---

## 1. Rework Proposal (with Demo Images and Video)

### 1.1 Kit Comparison (Live → Reworked)

| Live kit (in-game screenshot) | Reworked kit (concept) |
| --- | --- |
| ![Live kit](images/evidence/evidence-kit-panel-01.png) | ![Reworked kit](images/demo/demo-rework-kit-overview-01.png) |

> Left: the current in-game hero info page. Right: how the kit looks with this proposal's changes applied to the ability panel. Live gameplay footage for each ability follows its entry in 1.4.

### 1.2 First-Person View Fixes

> Addresses pain points 1–3. The three items below are **model and animation presentation** fixes, not number changes.

![Annotated first-person control UI issues: the dark block at the top blocks the view, the left hand is always visible at the bottom-left, and the energy blade and sword-holding pose fill the right edge of the screen](images/evidence/evidence-fpv-ui-annotated-01.png)

| Item | Live | After rework |
| --- | --- | --- |
| **Dark canopy piece at the top (pain point 1)** | While idling in first person, a dark mech-cockpit piece hangs down from the top center of the screen, sitting right over the main view area above the crosshair and interfering with aiming and spotting | **No longer blocks the view**: the piece is moved out of the frame in first person so the cockpit structure does not reach into the view (same as D.Va's mech-cockpit first person) |
| **Left hand (pain point 2)** | When not attacking or using an ability — in the idle state — the left hand (mech gauntlet) stays visible in the bottom-left corner, which looks very unnatural | **Hidden while idle**: the left hand is hidden from view when not attacking or using an ability, appearing only when left-hand motion is needed (e.g. raising the left hand to fire the RMB hand cannon and lowering it on release), matching the general design of other Overwatch heroes |
| **Right-hand sword pose (pain point 3)** | The pose looks like the arm is turned inward with the elbow tucked in, not matching the normal sword-holding pose in the third-person animation; almost the entire right edge of the screen is occupied by the green energy blade, with the whole wrist plus the blade in frame | **Normal sword-holding pose**: changed to a natural pose matching the third-person animation; **only the blade tip enters the screen**, no longer filling the right side or blocking the view |

**Comparison: same mech-cockpit first person**

| D.Va (mech-cockpit first person; cockpit does not block the view) | D.Mon live (dark block at top, left hand at bottom-left, energy blade at right) |
| --- | --- |
| ![D.Va first person: the cockpit does not block the center of the screen](images/evidence/evidence-fpv-dva-01.png) | ![D.Mon first person: dark block at top, left hand at bottom-left, energy blade at right](images/evidence/evidence-fpv-ui-01.png) |

### 1.3 Change Summary

| Item | Live | After rework | Pain points addressed | Design rationale |
| --- | --- | --- | --- | --- |
| First-person view (model / animation) | Dark canopy piece blocks the view while idle; left hand stays at the bottom-left; right-hand sword pose looks awkward with the whole energy blade filling the right side | **Remove the dark block** (cockpit does not reach into view); **hide the left hand while idle** (shows only for left-hand actions); **normal sword-holding pose with only the blade tip on screen** | Pain points 1, 2, 3 | A clean first-person view that doesn't block the crosshair or the right side; mech-cockpit view consistent with D.Va and the general hero design |
| Plasma Saber (LMB, primary fire) | Roles of the two side arms unclear; LMB is the Portable Fusion Repeater (heavy machine gun, 40 ammo) | **Plasma Saber becomes the LMB primary attack** (uses the live weapon); hitting enemies charges the hand cannon: each hit restores the energy of **5 shots** (about 20 energy, provisional); while holding the shield, LMB triggers the live "Surging Strike" | Pain point 5 | Makes the melee weapon the actual main weapon: hits charge energy, melee and ranged feed into each other, both weapons have a purpose |
| Hand cannon (RMB, secondary fire, working name) | RMB is Power Barrier; the live E "Fusion Repeater" is a rapid-fire machine gun with a countdown + cooldown | **RMB becomes the hand cannon** (raises the left hand to fire plasma bullets, reusing the live E firing): consumes energy; auto-recovers **1 s** after stopping; emptying energy triggers a **5 s recharge** (0 → 100); releasing RMB has a recovery; mutually exclusive with LMB | Pain point 5 | Introduces the core "energy replaces ammo" mechanic so the player actively manages energy instead of waiting on cooldowns |
| Power Barrier (hold E) | RMB: hold RMB to deploy a frontal energy barrier | **Moved from RMB to E**; animation unchanged; hold to raise, release to lower; **650 shield health**, recovers automatically after lowering, broken shield goes on cooldown — **same mechanics and values as live, no energy involved** | — | Frees RMB for the hand cannon; the shield keeps its live handling with no extra changes |
| Surging Strike (LMB while shielding) | After deploying Power Barrier, dash forward to damage enemies and knock them back | **Same as live**: LMB while shielding dashes forward, damaging and knocking back enemies; mechanics and cooldown identical to live | — | Keeps the shield's built-in attack; while shielding, LMB can only chain into Surging Strike |
| Propulsors (Left Shift) | Consumes fuel to surge in any horizontal direction | **Keeps all live mechanics and values**; **adds a high jump** (while holding Shift with the move-speed bonus, jumping becomes a high jump); holding Space during the high jump **flies a short distance diagonally along the take-off direction**; cannot change direction freely in the air; shares the same fuel tank with Propulsors and drops when fuel runs out | Pain point 4 | Adds vertical mobility and high-ground access while keeping the live horizontal surge feel — not D.Va-style omnidirectional free flight |
| Limit Break (Q, Ultimate) | A sweeping slash in place, grants overhealth and amplifies damage taken by enemies | **Keeps the live effects** (sweeping slash, overhealth, amplified damage taken, etc.); "restore fuel and hand cannon energy on hits" is not part of the ultimate itself and is provided by the new minor perk "Energy Surge" | Pain point 5 | Ultimate body unchanged; energy restore becomes an optional perk so players choose whether they want to chase after the ultimate |
| Minor perk · Energy Surge (new) | — (live minor perks: Beast Within, MEKA Mobility) | When Limit Break hits enemies, restores some fuel and hand cannon energy based on the number of enemies hit: **20% per enemy**, linear, **fully restored at 100% with 5 enemies hit** | Pain point 5 | Fixes the problem of "no fuel when the ultimate starts: one slash and you can't chase to finish the damage" |
| Major perk · MEKA Mobility (moved up from minor) | Minor perk: while holding Power Barrier, Propulsors fuel cost is reduced by 30% | **Moved to major perk (level 3)**; effect unchanged | — | Pairs with Power Barrier and fits better as a level 3 major perk |
| Major perk · Overstrike (removed) | Surging Strike gains 125% lifesteal | **Removed** | — | Conflicts with "Surging Strike stays as live"; removed in this proposal |
| Unchanged | Portable Fusion Repeater (live LMB weapon), passives "Eject!" "Call Mech" "role: Tank", minor perk "Beast Within", major perk "Focused Fusion" | Keep live version | — | — |

### 1.4 Ability-by-Ability Details (with Demos)

#### ① Plasma Saber (LMB)

- **Live**: Fast energy melee weapon.
- **After rework**: keeps the live Plasma Saber as the **LMB primary attack**.
- **Hit charging**: each Plasma Saber hit on an enemy fills **5 shots' worth** of hand cannon energy (about 20 energy, provisional).
- **While shielding**: while holding E with Power Barrier up, LMB triggers the live "Surging Strike" instead — no swing and no hand cannon.
- **Pain points addressed**: Pain point 5 (no standout mechanic; strength tied to numbers).
- **What it solves**: makes the Plasma Saber the main weapon — hits charge the hand cannon, melee and ranged form a loop.

**Live gameplay:**

![Live Plasma Saber swing gameplay: a sweeping green energy arc](images/evidence/evidence-plasma-saber-swing-01.png)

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
- **What it solves**: energy replaces ammo, turning D.Mon into a tank hero that requires energy management and rewards skill.

**Live gameplay (original E "Fusion Repeater"):**

![Live Fusion Repeater (E) gameplay: left hand raised for continuous fire](images/evidence/evidence-fusion-repeater-e-01.png)

#### ③ Power Barrier (E, hold)

- **Live**: right-click ability — hold RMB to deploy a frontal energy barrier.
- **After rework**:
  - Moved from **RMB** to **E**; animation unchanged.
  - Hold E to raise the shield, release E to lower it — same handling as the live right-click shield.
  - **650 shield health**, same value as live; **no energy mechanic involved**.
  - The shield recovers automatically after lowering; when broken it goes on cooldown — the same as live.
  - While shielding, LMB can chain into the live "Surging Strike".
- **What it solves**: frees RMB for the hand cannon while keeping the shield's live handling with no extra changes.

**Live gameplay (Plasma Saber + Power Barrier):**

![Live D.Mon third-person gameplay: Plasma Saber and Power Barrier](images/evidence/evidence-gameplay-01.png)

#### ④ Surging Strike (LMB while shielding)

- **Live**: after deploying Power Barrier, dash forward to damage enemies and knock them back.
- **After rework**: same as live — first raise Power Barrier (E), then press LMB to dash forward, damage and knock back enemies; **mechanics and cooldown are identical to live**.
- **What it solves**: keeps the shield's built-in attack; while shielding, LMB can only chain into Surging Strike.

#### ⑤ Propulsors (Left Shift)

- **Live**: consume fuel to surge in any horizontal direction (tags: Energy / Evade / Mobility; cooldown 1 s; +70% move speed; energy cost 30%/s, recovery 23%/s, 1 s recovery delay; knockback 6.4 m/s; speed burst 15%–155% for 0.28 s).
- **After rework**:
  - **Keeps all live mechanics and values.**
  - **New: high jump** — while holding Shift with the move-speed bonus, jumping becomes a high jump.
  - **New: short aerial flight** — holding Space during the high jump flies the mech an extra distance along the take-off direction (e.g. a forward high jump + holding Space extends forward and upward diagonally).
  - **No free steering in the air**: direction is locked during the flight; D.Mon cannot turn or hover freely in mid-air like D.Va — she can reach high ground, but it is not omnidirectional free flight.
  - **Shared fuel**: the high jump and aerial flight share the same fuel tank with Propulsors; when fuel runs out, the mech drops.
- **Pain points addressed**: Pain point 4 (no vertical mobility, cannot take high ground, inconsistent with the mech identity).
- **What it solves**: adds a high jump and diagonal flight to the mech — reach high ground, chase targets — while keeping the live horizontal surge feel.

#### ⑥ Limit Break (Q, Ultimate)

- **Live**: unleashes a sweeping slash that grants self overhealth and amplifies damage taken by enemies (damage 125 / deployables 187.5; range 20 m; +50% damage taken for 5 s; overhealth 250 base + 50 per enemy hit, 3 s decay delay; enemy move speed −50%–0% decaying over 2.5 s).
- **After rework**: keeps the live effects; "restore fuel and hand cannon energy based on the number of enemies hit" is not part of the ultimate itself and is provided by the new minor perk "Energy Surge".
- **What it solves**: the ultimate body stays as live; the "no fuel to chase after the ultimate" problem is solved by the "Energy Surge" perk.

#### ⑦ Perk Changes

| Level | Perk | Change | Effect |
| --- | --- | --- | --- |
| Minor (level 2) | Beast Within | Unchanged | Plasma Saber hits heal Power Barrier by 40 health |
| Minor (level 2) | **Energy Surge** | **New** | When Limit Break hits enemies, restores some fuel and hand cannon energy based on the number of enemies hit: +20% per enemy, linear, fully restored at 100% with 5 enemies hit |
| Major (level 3) | **MEKA Mobility** | **Moved up from minor** | While holding Power Barrier, Propulsors fuel cost is reduced by 30% |
| Major (level 3) | Focused Fusion | Unchanged | Fusion Repeater fires stronger shots with no spread at a slower rate |
| Major (level 3) | ~~Overstrike~~ | **Removed** | The old effect "Surging Strike gains 125% lifesteal" is removed |

### 1.5 Energy Mechanic (Provisional Numbers)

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

### 1.6 What Stays Unchanged

- Power Barrier's shield mechanic and values (650 shield health, auto-recovery after lowering, broken shield goes on cooldown), Surging Strike itself, Propulsors' live mechanics and values, Limit Break itself, passives "Eject!" "Call Mech" "role: Tank", minor perk "Beast Within", major perk "Focused Fusion" all keep the live version.
- The live LMB weapon "Portable Fusion Repeater" no longer appears as a weapon; its firing is reused as the RMB hand cannon.

---

## 2. At a Glance

- **Direction in one sentence**: built around D.Mon's **mobility** and around getting the most out of both weapons — the **Plasma Saber** and the **hand cannon** — the rework gives D.Mon a brand-new **energy mechanic**: energy replaces ammo, turning her into a tank hero that requires energy management and rewards mobility and skill; it also fixes the first-person view obstruction and sword-pose issues.
- **Core changes**: first-person view fixes (remove the top dark block, hide the left hand while idle, normal sword-holding pose); LMB and RMB swap (Plasma Saber on LMB, hand cannon on RMB); the shield moves from RMB to E and keeps the live version; Shift keeps the live version plus a new high jump / diagonal flight; new minor perk "Energy Surge", MEKA Mobility moves up to major, "Overstrike" removed.

| Item | Live in one sentence | After rework in one sentence | Change type |
| --- | --- | --- | --- |
| First-person view (model / animation) | Dark block blocks the view; left hand stays at the bottom-left while idle; right-hand sword pose looks awkward with the whole blade filling the right side | Remove the top dark block; hide the left hand while idle (shows only for left-hand actions); normal sword-holding pose with only the blade tip on screen | Modified |
| Portable Fusion Repeater (LMB) | Heavy machine gun, 40 ammo | No longer appears as a weapon; its firing becomes the RMB hand cannon | Removed |
| Plasma Saber (LMB) | Fast energy melee weapon | Becomes the LMB primary attack; hits charge the hand cannon (5 shots' worth of energy per hit) | Reworked |
| Hand cannon (RMB, working name) | Corresponds to live E "Fusion Repeater": activate rapid-fire machine gun | RMB raises the left hand to fire plasma bullets, consuming energy; auto-recovers 1 s after stopping; 5 s recharge when emptied; mutually exclusive with LMB | Reworked (moved from E) |
| Power Barrier | RMB: hold RMB to deploy a frontal energy barrier, 650 shield health | Moved to **E** (hold); animation, mechanics, and values same as live, no energy involved | Moved (kept as live) |
| Surging Strike | After deploying Power Barrier, dash forward to damage and knock back enemies | Triggers on LMB while shielding; mechanics and cooldown same as live | Kept |
| Propulsors (Left Shift) | Consumes fuel to surge in any horizontal direction | All live behavior kept; adds a high jump; holding Space during the high jump flies diagonally along the take-off direction; no steering in the air; shared fuel, drops when empty | Enhanced |
| Limit Break (Q) | A sweeping slash in place, grants overhealth and amplifies damage taken by enemies | Same as live; energy restore moved to the minor perk "Energy Surge" | Kept (restore moved to perk) |
| Perks | Minor: Beast Within / MEKA Mobility; Major: Overstrike / Focused Fusion | Minor: Beast Within / **Energy Surge (new)**; Major: **MEKA Mobility (moved up)** / Focused Fusion; Overstrike removed | +1 new / 1 moved up / 1 removed |

---

## 3. Pain Points

> The first-person UI pain points 1–3 (top dark block, left hand always visible while idle, sword pose) — their screenshots and fixes are placed up front in [1.2 First-Person View Fixes](#12-first-person-view-fixes). The gameplay and mechanics pain points follow below.

### 3.1 Gameplay and Mechanics Pain Points

#### Pain point 4: No vertical mobility — inconsistent with the mech-style identity, can't take high ground

- **What happens**: D.Mon's mech can only move along the ground and has no way to claim high ground.
- **Comparison**: for a mech hero, players generally expect D.Va-style omnidirectional flight; being stuck to the ground does not fit the mech-style design shared with D.Va.
- **Problem**: lacking vertical mobility, D.Mon cannot contest elevated positions, and the sense of space and pressure a mech should bring never shows.

#### Pain point 5: Tankiness and ally protection fall short of D.Va, and there is no standout mechanic

- **What happens**: although D.Mon has plenty of armor and a right-click shield, players report that her actual tankiness and ability to protect teammates are still worse than D.Va's.
- **Consequence**: the hero has no memorable standout mechanic, so her strength is tied entirely to numbers — **high numbers mean a high win rate; once the numbers drop, the win rate drops with them**.

---

## 4. Rework Direction and Principles

### 4.1 Direction (one sentence)

Built around D.Mon's **mobility** and around getting the most out of both weapons — the **Plasma Saber** and the **hand cannon** (reusing the live "Fusion Repeater") — the rework gives D.Mon a brand-new **energy mechanic**: energy replaces ammo, turning D.Mon into a tank hero whose player must manage her energy — mobile and agile; it also brings the first-person control UI back in line with the general design of other heroes.

### 4.2 Goals (by priority)

1. **First-person control UI**: remove the dark block that blocks the view; hide the left hand while idle and show it only for left-hand actions; use a normal sword-holding pose with only the blade tip on screen.
2. **Mobility**: Propulsors keep the live horizontal surge and add a high jump and diagonal flight — reach high ground, chase targets.
3. **Both weapons must shine**: LMB Plasma Saber hits charge the hand cannon; RMB hand cannon spends energy for damage; the two weapons form a loop.
4. **A brand-new energy mechanic**: energy replaces ammo, requiring the player to actively manage energy (recovery after stopping, recharge when emptied, energy on melee hits).

### 4.3 Principles / What We Deliberately Don't Do

- **Keep the live handling**: Power Barrier (650 shield health, recovery after lowering, cooldown when broken, no energy), Surging Strike, Propulsors' live mechanics, and Limit Break itself all stay as live.
- **No D.Va-style omnidirectional flight**: flight only travels a short distance along the take-off direction and cannot be steered in the air — it is not free mid-air mobility.
- **Only the above changes**: passives, Call Mech, Beast Within, and Focused Fusion keep the live version — no extra changes.

---

## 5. Live Kit Data (in-game panel)

> Values come from in-game hero info panel screenshots (see "Evidence" for each row).

| Item | Live values | Evidence |
| --- | --- | --- |
| Role / hero stats | Tank; health 675; move speed 5.5; ammo 40 | [evidence-kit-panel-01.png](images/evidence/evidence-kit-panel-01.png) |
| **Plasma Saber (primary fire)** | Fast energy melee weapon | [Gameplay: swing](images/evidence/evidence-plasma-saber-swing-01.png) |
| **Portable Fusion Repeater (primary fire)** | Heavy machine gun; ammo 40 | [evidence-kit-panel-01.png](images/evidence/evidence-kit-panel-01.png) |
| **Power Barrier (RMB)** | Hold RMB to deploy a frontal energy barrier; 650 shield health | [Gameplay: Plasma Saber + Power Barrier](images/evidence/evidence-gameplay-01.png) |
| **Propulsors (Left Shift)** | Consumes fuel to surge in any horizontal direction; cooldown 1 s; +70% move speed; energy cost 30%/s, recovery 23%/s, 1 s recovery delay; knockback 6.4 m/s; speed burst 15%–155% for 0.28 s | [evidence-kit-panel-01.png](images/evidence/evidence-kit-panel-01.png) |
| **Fusion Repeater (E)** | Activates a rapid-fire machine gun | [Gameplay: left hand raised for continuous fire](images/evidence/evidence-fusion-repeater-e-01.png) |
| **Surging Strike** | After deploying Power Barrier, dash forward to damage enemies and knock them back | [evidence-kit-panel-01.png](images/evidence/evidence-kit-panel-01.png) |
| **Limit Break (Q)** | Charge 2,000; damage 125 (heroes) / 187.5 (deployables); +50% damage taken; range 20 m; overhealth 250 base + 50 per enemy hit, 3 s decay delay; enemy move speed −50%–0%, decaying to 0% over 2.5 s; effect duration 5 s | [evidence-kit-panel-01.png](images/evidence/evidence-kit-panel-01.png) |
| **Call Mech** | Reassembles the mech | [evidence-kit-panel-01.png](images/evidence/evidence-kit-panel-01.png) |
| **Passives** | Eject!: when the mech is destroyed, D.Mon ejects from it; role: Tank | [evidence-kit-panel-01.png](images/evidence/evidence-kit-panel-01.png) |
| **Minor perks** | Beast Within: Plasma Saber hits heal Power Barrier by 40 health; MEKA Mobility: while holding Power Barrier, Propulsors fuel cost is reduced by 30% | [evidence-kit-panel-01.png](images/evidence/evidence-kit-panel-01.png) |
| **Major perks** | Overstrike: Surging Strike gains 125% lifesteal; Focused Fusion: Fusion Repeater fires stronger shots with no spread at a slower rate | [evidence-kit-panel-01.png](images/evidence/evidence-kit-panel-01.png) |

---

## 6. Sources

- Live data and gameplay footage: in-game hero info panel screenshots and first-person / third-person gameplay captures, see [images/evidence/](images/evidence/).
- Reworked kit concept image (AI-generated, illustrative): [images/demo/demo-rework-kit-overview-01.png](images/demo/demo-rework-kit-overview-01.png).
- Cover: in-game hero selection screen screenshot (D.Mon).

---

## 7. Disclaimer and License

- **Unofficial fan project**: this repository is not affiliated with Blizzard Entertainment; all views are personal player opinions. Overwatch and all related characters, images, and trademarks are the property of Blizzard Entertainment.
- **Original content license**: original text, rework concepts, and demo assets in this repository are licensed under CC BY-NC-SA 4.0 (Attribution-NonCommercial-ShareAlike), no commercial use.

---

*Author: tangjunhao*