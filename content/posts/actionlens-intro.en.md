+++
title = "ActionLens: See the Area, Potency and Healing of Your FFXIV Actions in the Tooltip"
date = 2026-12-23T17:00:00+09:00
draft = false
description = "A guide to ActionLens, a Dalamud plugin for FFXIV. It adds area figures, AoE break-even target counts, damage- and heal-over-time totals, estimated healing, and the timing and destination of movement skills to action tooltips. Covers installation, settings, the area preview and the healing simulation."
summary = "A guide to ActionLens, a Dalamud plugin for FFXIV. It adds area figures, AoE break-even target counts, damage- and heal-over-time totals, estimated healing, and the timing and destination of movement skills to action tooltips. Covers installation, settings, the area preview and the healing simulation."
categories = ["FFXIV"]
tags = ["FFXIV", "Dalamud", "ActionLens", "AoE", "Tooltip", "Healer", "Action Area", "Potency Comparison", "Healing", "CSharp", "Direct3D 11", "Personal Project", "AI-Assisted Development"]
series = ["Dalamud Plugins"]
showtoc = true
tocopen = true
math = false
ogImage = "/images/posts/actionlens/og-en.png"
+++

{{< portrait_image src="/images/posts/actionlens/icon.png" alt="ActionLens icon: a magnifying glass showing a green circle for you, a cone-shaped area and a red diamond for an enemy" width="150" >}}

{{< ai_translation_notice source="/posts/actionlens-intro/" title="AI-assisted English edition" >}}
I developed `ActionLens` with AI assistance, and AI also helped draft and translate this article.  
The content was checked against the source code, README and development notes of version 0.2.0.0.  
Version 0.2.0.0 adds [speed-adjusted values](#speed-adjusted-potency) for damage and healing over time.
{{< /ai_translation_notice >}}

{{< summary title="Quick Summary" >}}
- `ActionLens` is a Dalamud plugin that adds area figures, potency comparisons and estimated healing to FFXIV action tooltips
- Hover over an action to see how many targets make an AoE worthwhile, or roughly how much a heal restores
- For movement skills, it shows measured values for when you start moving, when you arrive and where you stop
- It also includes an area preview you can drag around, and a simulation that compares healing between gear sets
- It never automates actions, and it does not show enemy attack areas or telegraphs
{{< /summary >}}

{{< linkcard
  url="https://github.com/ungeho/ActionLens"
  title="GitHub: ungeho/ActionLens"
  desc="Source code, README, development notes and issue tracker (documents are mostly in Japanese)."
  meta="Repository"
/>}}

## Why I made it

FFXIV tooltips already list an action's potency and range. Even so, some things are not obvious from reading them.

- Where is the circle centered, and how far does it reach?
- How many targets does an AoE need to beat a single-target action? What if its potency drops after the first target?
- What does a heal over time add up to if it runs its full duration?
- With my current gear, roughly how much HP does this heal restore?
- After I use a movement skill, when do I start moving, and where do I stop?

You can work most of this out, look it up or measure it yourself. But doing so again every time level sync changes your actions, or whenever you return to a job after a break, gets tedious.

So I made a plugin that **puts the information you need right where you are already looking**. The goal is to make actions easier to understand. It does not play for you or tell you which button to press next.

> [!TIP] If you just want the basics first
> To quickly grasp area shapes and combo order on a new job, or one you have not played for a while, try [SimpleLens](/en/posts/simplelens-intro/), which replaces the description with icons. Its article explains [how the two differ](/en/posts/simplelens-intro/#how-it-differs-from-actionlens).

> [!NOTE] About the images in this article
> There are no in-game screenshots in this article. Every image is one of the following, as noted in its caption.
>
> - **Rendered sample**: output from the plugin's own drawing code, run outside the game
> - **Illustration**: a figure made for this article

## Installation

You need [XIVLauncher](https://goatcorp.github.io/) with Dalamud enabled. ActionLens is installed from a custom plugin repository.

{{< section_label tone="blue" >}}Repository URL{{< /section_label >}}

```url
https://raw.githubusercontent.com/ungeho/MyDalamudPlugins/master/pluginmaster.json
```

{{< steps >}}
1. **Open the Dalamud settings**  
   Start the game with XIVLauncher and type `/xlsettings` in chat.
2. **Add the repository**  
   On the Experimental tab, paste the URL above under Custom Plugin Repositories, press the "+" button on the right, and save.
3. **Install the plugin**  
   Open `/xlplugins`, search for "ActionLens" and install it.
4. **Check that it works**  
   Hover over an action, for example on your hotbar. If an "Area:" line appears at the bottom of the tooltip, you are done.
{{< /steps >}}

After installation:

| To do this | Do this |
|---|---|
| Change settings | Type `/actionlens` in chat |
| Update | New versions appear in `/xlplugins`; update from there |
| Turn it off for a while | Disable ActionLens in `/xlplugins` |
| Remove it | Disable it in `/xlplugins`, then delete it. Tooltips return to normal |

> [!WARNING] Before you use it
> Dalamud and its plugins are not official FFXIV features. Use them at your own discretion and risk. Right after a game update, the plugin may not work, or its values may be out of date, until a new version is released.

## Extra information in the tooltip

Basic use is simply **hovering over an action**. ActionLens adds its text below the game's own description.

![Illustration of the information added to the Afflatus Misery tooltip, with numbered parts](/images/posts/actionlens/tooltip-en.png "Illustration. The text is the plugin's actual output (White Mage, level 100, Normal mode, application delay set to show for all measured actions)")

The numbers mean:

1. **Area**: shape, center, and radius or width
2. **Potency comparison**: how many targets it takes to beat other actions
3. **Relative potency**: a multiplier against a commonly used AoE action
4. **Falloff**: potency on additional targets, and totals by target count
5. **Application delay**: the time from the notification of the action's result to the notification that updates HP and statuses. It is not the time since you used the action ([explained below](#time-between-use-and-effect)). By default this appears only for important actions, so for Afflatus Misery you need to change the setting
6. **Area figure**: the shape, and where you and the target are

Not every line appears every time. Only what applies to the action, and what there is data for, is shown.

### Three display modes

You can choose how much to show.

| Mode | Good for |
|---|---|
| Normal | Everyday use, with short conclusions (default) |
| Detailed | Conditions, evidence and multipliers for each target count |
| Developer | Investigating problems; shows internal data as well |

Here is the same Afflatus Misery in the Detailed mode.

{{< collapse summary="See an example of the Detailed mode" >}}
```text
Area: Circle centered on target, radius 5y
Range: 25y
Blood Lily ready: Higher potency than Glare III and Holy III at any target count
From 3 Lilies (per GCD over 4): Equal potency to Glare III with 1 target(s); Higher total potency than Glare III with 2+ targets. Higher potency than Holy III at any target count
Potency comparison (of N enemies, AoE actions hit all N, single-target actions hit 1)
 ・Reverses at: never
Based on description potency only (excludes buffs, additional effects and resources; not an optimal-action judgement)
Relative potency with Holy III as 1.00 (same number of targets; AoE hits every enemy)
 ・Ratio: 1 target: 9.33, 2: 7.00, 3: 6.22, 4: 5.83, 5: 5.60
 ・Method: One GCD each
Falloff: first target 1400, others 700 (50%); total 2100 with 2, 2800 with 3
Application delay: about 0.58s (measured on one target)
ActionEffect→EffectResult time difference in ACT logs
Delay is based on records where the effect applied to a single target (not verified for multiple targets)
```
{{< /collapse >}}

If the detailed view feels long, you can turn off the calculation basis, detailed conditions, supplementary notes and glossary separately. Results, the conditions they depend on, and important notes such as "unverified" always stay.

## Area figures

The upper right of the tooltip shows the shape of the area as a small figure. Before reading a word, you can tell whether it is a circle around you, a circle around the target, or a line in front of you.

![Area figures of eight actions: circle around you, circle around the target, line, cone, placed healing area, line attack with circle heal, attack with movement, and self mitigation](/images/posts/actionlens/figures-en.png "Rendered sample (output outside the game). The figures come from the plugin's drawing code; names and notes were added for this article")

Colors show the type of effect, and symbols show positions.

| Color | Effect | Symbol | Meaning |
|---|---|---|---|
| Gold | Attack | Green circle | You |
| Vermilion | Offensive support | Red diamond | Enemy |
| Light blue | Healing and sustain | Yellow-green square | Ally |
| Blue | Defense and mitigation | White cross | Ground location |
| Purple | Control and debuffs | White triangle | Pet or object |
| Gray | Unclassified or unknown | Dashed outline | Unknown or unverified size |

The full list is on the Legend tab of the settings window.

> [!TIP] Comparing sizes
> This figure is a schematic and is **not to scale**. To compare sizes, use the numbers on the "Area:" line or the [area preview](#try-it-out-in-the-area-preview) described below.

## How many targets make an AoE worthwhile?

This is the part I most want you to try. ActionLens calculates **the number of targets at which the total potency of an AoE overtakes a single-target action**.

For a level 100 White Mage, Glare III (single target) has a potency of 350 and Holy III (AoE) has 150. With two targets, Holy III reaches only 300. With three it reaches 450 and pulls ahead.

![Line chart of total potency by target count. Glare III stays at 350, while Holy III rises by 150 per target and overtakes at three targets with 450](/images/posts/actionlens/chart-en.png "Illustration. Theoretical values calculated from the potency in the descriptions only")

The tooltip shows just the conclusion in one line. The other action's tooltip shows the same thing from its own side. These are excerpts from the Normal mode.

{{< compare left="Single-target actions" right="AoE actions and combos" >}}
**Fell Cleave** (Warrior)  
`Lower total potency than Decimate with 4+ targets`

**Carve and Spit** (Dark Knight)  
`Lower total potency than Abyssal Drain with 3+ targets`
<!--split-->
**Holy III** (White Mage)  
`Higher total potency than Glare III with 3+ targets`

**Brutal Shell** (Gunbreaker)  
`AoE combo: higher potency than single-target combo with 3+ targets`
{{< /compare >}}

The result follows your effective level. If level sync changes the actions you can use, it changes what is compared too. Combos are compared with each other by average potency. If a result depends on something, such as spending all of your gauge, the text says so.

### Relative potency

ActionLens also shows how other AoE attacks compare with your basic AoE, which counts as 1.00. This covers all 21 regular jobs.

```text
vs Holy III: 6.22× (3 targets), 5.60× (5 targets)
```

> [!IMPORTANT] "Higher potency" does not mean "use this"
> Comparisons are **theoretical values based only on the potency in the descriptions**. AoE actions are assumed to hit every enemy in the stated count. Buffs, additional effects, resource generation and how often a cooldown is available are not included. Even when a comparison includes damage over time, it leaves out the [speed adjustment](#speed-adjusted-potency). The result does not guarantee an optimal rotation. Treat it as one piece of information.

## Totals for falloff, multiple hits and effects over time

ActionLens does the arithmetic you would otherwise do in your head.

| Type | Example | What it shows |
|---|---|---|
| Falloff | Shoha | First target 640, others 384 (60%); total 1024 with 2, 1408 with 3 |
| Multiple hits | Dream Within a Dream | Total potency: 540 (180 × 3 hits) |
| Damage over time | Dia | Total potency: 935 (85 initial + 85 ×10 over time) [assumed] |
| Heal over time | Medica III | Total cure potency: 1125 (250 initial + 175 ×5 over time) [assumed] |
| Placed heal | Asylum | Total cure potency: 990 (110 on placement + 110 ×8 over time) [measured] |

For effects over time, the thing to watch is the **number of ticks**. Descriptions give only a duration, and the actual number of ticks can vary by action. A mark therefore shows where the number comes from.

{{< term_card term="Marks for the number of ticks" tone="mint" >}}
- **[measured]**: counted in the game
- **[published]**: taken from published material, not verified in the game
- **[assumed]**: worked out from the duration, assuming one tick every 3 seconds
{{< /term_card >}}

Totals assume the effect runs to the end. If the enemy dies or leaves the area early, you get less.

### Speed-adjusted potency

Each tick of damage over time (DoT) and healing over time (HoT) grows with Spell Speed or Skill Speed. The totals in the table above are **simply the potency in the description multiplied by the number of ticks and added up**, without that increase.

Since version 0.2.0.0, ActionLens also shows **the total with the increase from your current stats** below them. Here is Medica III (White Mage at Lv100, assuming 1200 Spell Speed):

```text
Total cure potency: 1125 (250 initial + 175 ×5 over time) [assumed]
Speed-adjusted cure potency: 1156.5 [assumed]
Spell Speed adjustment +3.6%
```

Only the 175 ×5 over time grows. The initial 250 stays the same.

The stat depends on the type of action.

| Effect | Stat used |
|---|---|
| DoT from weaponskills (such as Higanbana) | Skill Speed |
| DoT from spells (such as Dia) | Spell Speed |
| HoT from healers and casters | Spell Speed |
| HoT from physical jobs (such as Aurora) | Spell Speed (**provisional**) |
| DoT from physical jobs' abilities (such as Salted Earth and Doton) | Undetermined, so **on hold** |

The DoT rules come from the official descriptions and published material. **They have not been measured in the game.** For HoTs, only some healer actions have been checked against measurements.

{{< term_card term="On hold and provisional" tone="mint" >}}
- **On hold**: it is unverified whether, or by which stat, the action is adjusted. **It does not mean there is no adjustment**
- **Provisional**: calculated with a tentative rule based on the official descriptions. It has not been measured on physical jobs
{{< /term_card >}}

> [!NOTE] Treat it as a guide
> This is a potency equivalent, not actual damage or healing. The comparisons of single-target and AoE actions and the relative potency do not include it. If you do not need it, turn it off on the Display tab of the settings.

## Estimated healing and barriers

This one is for healers. ActionLens converts cure potency into **an amount of HP** using your current stats.

These examples use sample stats prepared for this article.

```text
Cure II      Est. healing: 62.11k ± 1.87k
Medica III   Est. healing: 89.78k ± 4.13k [unverified conditions]
Adloquium    Est. healing: 23.29k ± 0.70k
             Est. barrier: 41.93k ± 1.27k [unverified conditions]
```

`k` means thousand, so `62.11k ± 1.87k` is an expected range of roughly 60,200 to 64,000. The `±` is the random spread of a **normal (non-critical)** heal. For actions with a heal over time, this is the total. The Detailed mode also shows critical heals and the amount per tick.

{{< compare left="Good uses" right="What it cannot tell you yet" >}}
- Comparing heals under the same conditions
- Getting a feel for what a gear change does
- Getting a rough idea of your healing while synced
<!--split-->
- An exact match with the actual amount healed
- Values that include healing buffs
- How much damage a barrier really absorbs (unverified)
{{< /compare >}}

### How it differs from "Total cure potency"

Estimated healing is not just the total cure potency converted into HP. **Each HoT tick includes the same speed bonus as the speed-adjusted cure potency.**

| Shown as | Medica III example | Speed bonus |
|---|---|---|
| Total cure potency | 1125 (250 initial + 175 ×5 over time) | Not included. Stays the same whatever your stats are |
| Speed-adjusted cure potency | 1156.5 | Included in the 175 ×5 over time |
| Estimated healing | 89.78k ± 4.13k | Included in the 175 ×5 over time, but not in the 250 initial |

This example assumes 1200 Spell Speed, which makes the healing over time 1.036 times as large.

The bonus is already included, so there is no need to apply it to the estimate again.

HoTs use Spell Speed on every job. This was consistent with measurements on healers, but it is unverified on physical jobs, so their estimates are marked `[unverified conditions]` (version 0.1.0.0 used Skill Speed for physical jobs). ActionLens does not estimate DoT damage. For DoTs, it goes only as far as the speed-adjusted potency.

Estimated healing is not shown for actions your current job or level cannot use.

### What can be estimated

The calculation uses **provisional coefficients** based on in-game measurements. It supports effective levels 70–79, 90 and 100, and shows no estimate at other levels. If an untested condition is involved, the value is marked `[unverified conditions]`.

## Time between use and effect

There is a short gap between pressing a button and the damage or mitigation taking effect. How long that gap is depends on **where you start and stop measuring**. The key press, the input handling inside the game, the use request, ActionEffect, and the moment an effect applies or a movement starts are **all different points in time**.

![Five points in time in a row: key press, input handling inside the game, use request, ActionEffect and EffectResult. The time from the key press to the input handling is not measured. Movement times start at the use request, and the application delay runs from ActionEffect to EffectResult](/images/posts/actionlens/move-clock-en.png "Illustration. Lengths are not to scale")

| Point in time | What happens | How ActionLens uses it |
|---|---|---|
| Key press | The physical input on a key or mouse | **Not measured** |
| Input handling inside the game | The game receives the input and starts processing the action | The earliest point recorded. The wait for a queued action starts here |
| Use request | The game sends a request to use the action | Starting point of the **movement skill times** |
| ActionEffect | Notification of the action's result, including the damage amount | Starting point of the **application delay** |
| EffectResult | Notification that updates HP and statuses. The HP on your screen changes with it | End point of the **application delay** |

ActionEffect and EffectResult are both **notifications that can be observed from outside**. The moment when the server internally judges a hit or damage cannot be observed, so ActionLens does not treat them as the same thing.

### From the key press to ActionEffect

Even an instant action, one without a cast time, does not give its result the moment you press the key. These are the times recorded with ActionLens.

| Interval | Observed time |
|---|---|
| Key press → input handling | **Not measured** |
| Input handling → use request (not queued) | Almost 0s (4.3ms at most in 217 uses) |
| Input handling → use request (queued) | Median 383ms, maximum 596ms (341 uses) |
| Use request → ActionEffect (instant, not queued) | Median 56ms, **maximum 131ms** (216 uses) |

None of these intervals is part of the application delay. Movement times count from the use request, so they leave out everything before it, and you do not need to add the time from the use request to ActionEffect.

Queuing means pressing a key before the animation lock or recast of the previous action has ended. In that case **the use request itself goes out later**, so ActionEffect and any movement after it all shift back together.

> [!NOTE] Conditions and limits of these values
> - The time from physically pressing a key to the start of the input handling inside the game is not measured. Delays from the keyboard, the mouse or frame timing before that point are not part of any value above
> - The values were recorded on one network connection, with other plugins loaded that can affect how input is handled
> - The times are when this PC processed each notification. Network latency, server processing and frame timing are mixed together and cannot be separated
> - 131ms is the largest value observed, not an upper limit. Across 571 uses that include queued actions, the largest was about 170ms. Other connections may take longer

### The application delay is not "time since use"

The "Application delay" in the tooltip is the **difference between the times of ActionEffect and EffectResult** in ACT logs. It includes neither the wait for a queued action nor the wait between the use request and ActionEffect.

Tomahawk makes the difference clear.

| Time measured | Tomahawk | How it was measured |
|---|---|---|
| Application delay (ActionEffect → EffectResult) | about 0.71s | 930 uses in ACT logs. Nearly the same every time |
| Use request → EffectResult | 0.74–0.83s | 29 uses measured with ActionLens. Varies with the network connection |

The second value **already includes** the time from the use request to ActionEffect.

If you want your opening Tomahawk to land exactly when the countdown reaches zero, you need the second value. For the four tank ranged attacks, ActionLens therefore shows a guide based on it on a separate line.

```text
Application delay: about 0.71s
To land at 0: use at about 0.8s left
```

This guide is a reference value measured on one network connection. The attack can land slightly before or after zero. It applies when the attack is your first action and is not queued, and it does not include the time from the key press until the game handles the input.

> [!TIP] Do not count the same wait twice
> "About 0.8s left" already contains both the time from the use request to ActionEffect and the application delay. Adding 0.71s or 131ms to it would count the same time twice.

### When does mitigation start?

For defensive actions, the tooltip shows **when the mitigation or barrier is applied** instead of the EffectResult time. There are two types.

{{< compare left="Applied when the use is accepted" right="Applied slightly later" >}}
**Divine Veil**  
`Defense starts: when the use is accepted`

This means the time of ActionEffect, not the moment you press the button.
<!--split-->
**Reprisal**  
`Defense delay: about 0.62-0.67s (first enemy)`

This is counted from ActionEffect. With several enemies, each one after the first gets it slightly later.
{{< /compare >}}

By default, the application delay appears only for **tank ranged attacks and defensive actions**. You can change it to "All measured actions" or "Hidden" in the settings.

> [!CAUTION] Leave yourself a margin
> All times are approximate and come from the environment they were measured in. They do not guarantee that a last-moment mitigation will work. Actions that have not been measured show nothing.

## How movement skills move

For movement skills, the tooltip shows **when you start moving, when you arrive and where you go**. 28 actions have been measured.

```text
Movement (from use): starts about 0.72s / ends about 1.09s (reference value)
Destination: about 0.5m short of the edge of the target's hitbox
```

This is Primal Rend. The times start at the **use request**, and show when your position in your own game client (the client position) starts to change and when it stops. The tooltip writes these distances in `m`, which are the same length as yalms.

**You do not start moving the moment you press the key.** This is the order of events.

{{< steps >}}
1. **You press the key**  
   You do not move yet. The time until the game handles the input is not measured. If the action is queued, it then waits until the use request goes out (up to about 0.6s in the measurements). The tooltip times include neither of these.
2. **The use request goes out**  
   The tooltip times start here. You still do not move right away.
3. **You start moving (starts)**  
   For Primal Rend, this is about 0.72s after the use request.
4. **You stop (ends)**  
   This is about 1.09s after the use request. It is not counted from the start of the movement, so do not add it to 0.72s.
{{< /steps >}}

ActionEffect has no fixed place in this order. With Hissatsu: Gyoten and Elusive Jump, for example, the movement sometimes started before ActionEffect arrived. So **you do not need to add the time from the use request to ActionEffect (such as the 131ms maximum) to the movement times.** Only two things come before the starting point: the wait for a queued action, and the unmeasured time from the key press to the input handling.

### Two gap closers can move very differently

Compare Onslaught and Primal Rend, both gap closers for Warrior.

| | Onslaught | Primal Rend |
|---|---|---|
| Movement starts (from the use request) | about 0.08–0.16s | about 0.72s |
| Movement ends (from the use request) | about 0.37–0.41s | about 1.09s |
| Time spent moving | about 0.22–0.31s | about 0.35–0.38s |
| Destination | about 0.5m short of the edge of the target's hitbox | about 0.5m short of the edge of the target's hitbox |
| ActionEffect → EffectResult (ACT logs) | about 0.62–0.67s | about 1.15–1.20s |
| Movement measurements | 17 uses | 8 uses (fewer than 10, so marked as a reference value) |

Both stop at the same kind of place, and they spend a similar time moving. The big difference is **how long they wait before moving**. After the use request, Onslaught moves in about 0.1 seconds. Primal Rend stays where it is for about 0.7 seconds, then leaps in.

The arrival time also hardly changes when you use them from farther away. Primal Rend arrived after about 1.1 seconds both from about 3 yalms and from about 19 yalms, because you move faster over a longer distance.

With other gap closers alongside, the difference in the start is easy to see.

![Start and arrival times of six gap closers. Hissatsu: Gyoten 0.06s to 0.35s, Onslaught 0.08–0.16s to 0.37–0.41s, Intervene 0.28s to 0.45s, Shadowstride 0.21s to 0.54s, Primal Rend 0.72s to 1.09s, Stardiver 0.79s to 1.11–1.14s](/images/posts/actionlens/move-times-en.png "Illustration. Made from values measured with ActionLens")

> [!TIP] You cannot add the end of the movement and the application delay
> The tooltip of Intervene shows `Application delay: about 0.44s` next to `ends about 0.45s`. The numbers look alike, but the first counts from ActionEffect in ACT logs, and the second from the use request measured with ActionLens. The starting points and the clocks are different, so they cannot be added or subtracted.
>
> Damage does not land at the moment you arrive, either. EffectResult was processed about 0.28–0.39s after the movement ended for Onslaught, and about 0.09–0.18s after it for Primal Rend. Some actions, such as Hissatsu: Yaten, apply while you are still moving.

### What decides where you end up?

The destination also depends on the action.

![Four ways a destination is decided: short of the edge of the target circle, away from the center of the target, the way you are facing, and a chosen location or placed object](/images/posts/actionlens/move-dest-en.png "Illustration. Not to scale")

| Destination is based on | Examples | What the measurements showed |
|---|---|---|
| The edge of the target's hitbox (target circle) | Onslaught, Primal Rend, Shadowstride, Corps-a-corps | Your center stops about 0.5m short of the edge |
| Away from the center of the target | Displacement (15m), Repelling Shot (10m), Hissatsu: Yaten (10m) | You move straight away from the target even when facing sideways. The distance counts from where you used it |
| In front of or behind you | En Avant (10m forward), Smudge (15m forward), Elusive Jump (15m back) | The direction of the target does not matter |
| A chosen location | Shukuchi | You land exactly on the chosen location |
| The position of a placed object | Regress (Hellsgate), Between the Lines (Ley Lines) | You land exactly on the position in the use request |
| No movement | High Jump | It looks like a jump, but the client position does not change |

Measuring targets of different sizes showed that gap closers use **the edge, not the center, of the target**. You stop 1.5m from the center of an enemy with a 1m radius, and 9.5m from the center of an enemy with a 9m radius. Both are 0.5m from the edge.

The difference in direction matters when you react in a hurry. Displacement takes you away from the target, but Elusive Jump takes you **behind your own body**. In a measurement with my back to the enemy, it jumped toward the enemy.

### Reading the values, and what is still unknown

{{< term_card term="How to read movement values" tone="lavender" >}}
- **Every time is based on measurements**: all 28 actions were measured in the game
- **The `(reference value)` mark**: the action was measured fewer than 10 times. The value is not a calculation or a guess, but it may change with more measurements. So far only Onslaught, with 17 uses, has no mark
- **Times shown as a range**: the measurements varied by more than 0.03s. A value such as `about 0.08-0.16s` runs from the lowest to the highest
{{< /term_card >}}

The measurements were taken at level 100, on one network connection, with other plugins loaded that can affect how input is handled. Positions were checked once per frame, so there is an error of about one frame (up to about 0.03s).

These conditions are **unverified**:

- Connections with high latency, and setups without other plugins
- Places with height differences or obstacles
- Targets that keep moving
- Thunderclap, Slither and Icarus used on an **ally** (the tooltip says "enemy target")
- Your position as seen by the server or by other players

> [!WARNING] "I had not moved yet" does not mean you were safe
> Only the position in your own game client was measured. These values cannot tell you which position an enemy attack or a knockback is judged against.

## Try it out in the area preview

`/actionlens preview` opens a separate window. Unlike the tooltip figure, this is **drawn to scale on a grid marked in yalms**.

![Area previews of Holy III, Afflatus Misery and Liturgy of the Bell, with effect areas and dotted range circles over a grid](/images/posts/actionlens/preview-en.png "Rendered sample (output outside the game). From left: centered on you, on the target, and on a ground location")

{{< steps >}}
1. **Choose an action**  
   Pick a job and effective level, or filter by name. Turn on "Follow the hovered action" to switch to whichever action you hover over.
2. **Drag the target or location**  
   Move the enemy or location marker and the area moves with it. The window shows the distance from you, and whether it is out of range.
3. **Set the scale**  
   Automatic is usually fine. To compare the sizes of several actions, fix the scale so that they are all drawn the same way.
{{< /steps >}}

The filled shape is the area of effect, and the dotted circle is the range. These two are easy to confuse, so they are drawn differently.

Unknown dimensions are never presented as known. The angle of a cone cannot be read from the game data, so cones are drawn as a hatched, dashed placeholder and labeled as not being the actual area. Areas are also measured from centers. Whether an enemy's hitbox size counts is unverified, so it is not included.

## See the size in the world

"Show in the world" in the preview, or `/actionlens world`, draws the selected area over the game view. It answers the question "how big is an 8-yalm radius, really?" right at your character's feet.

![Four samples showing Holy III, Afflatus Misery, Bioblaster and Doom Spike drawn on a ground grid in perspective](/images/posts/actionlens/world-en.png "Rendered sample (output outside the game). The grid background is for explanation and is not the game screen")

> [!IMPORTANT] Only out of combat and outside duties
> It works only in cities, open-world fields, inns, housing and barracks, and it is off by default. It turns off when combat starts, when you enter a duty, change areas or watch a cutscene, and it does not come back by itself. **It is not a tool for seeing areas while you fight.**

Turn on "Fix virtual positions" to leave the target marker where it is. You can then walk toward it or away from it to get a feel for the distance and where you need to stand.

In the world, unknown dimensions are not drawn even as a placeholder. That is why Bioblaster, a cone, is only a line in the sample.

### Two drawing methods

The standard method uses ImGui and draws on a flat plane at the height of your feet. There is also an **experimental method** that uses Direct3D 11 to follow the terrain.

{{< compare_images
  left="/images/posts/actionlens/stairs-standard.png"
  right="/images/posts/actionlens/stairs-d3d11.png"
  leftAlt="Circle drawn at the foot of stairs with the standard method: a flat circle overlapping the stairs"
  rightAlt="Circle drawn at the foot of stairs with the D3D11 method: the circle follows the steps"
  leftCaption="Stairs: standard (ImGui), on a flat plane"
  rightCaption="Stairs: D3D11 (experimental), along the steps"
>}}

{{< compare_images
  left="/images/posts/actionlens/wall-standard.png"
  right="/images/posts/actionlens/wall-d3d11.png"
  leftAlt="Circle drawn with the standard method: its color covers the wall and the boxes standing in for the UI"
  rightAlt="Circle drawn with the D3D11 method: it is hidden behind the wall and the boxes standing in for the UI"
  leftCaption="Wall and UI: standard (ImGui), drawn in front"
  rightCaption="Wall and UI: D3D11 (experimental), hidden behind"
>}}

*Rendered samples of a test scene, not the game screen. The dark boxes stand in for the game UI, and the marker for your own position is omitted on the D3D11 side.*

| | Standard (ImGui) | D3D11 (experimental) |
|---|---|---|
| Default | Used when you turn on the world display | **Off**. You choose it each time (not saved) |
| Slopes and stairs | Does not follow them. Draws on a flat plane at the height of your feet | Follows them, except for steep surfaces |
| Walls, characters and the game UI | Drawn in front | Hidden behind |
| Verification | Display checked in the game | Only basic operation checked in the game |

Turn on the D3D11 method with "Follow the terrain (experimental)" in the preview. It reads the game's rendering results, so it may not work in some environments or after a game update, and it **could make the game unstable**. Behavior under different resolution and upscaling settings has not been verified. If you have trouble, go back to the standard method.

**Neither method shows the actual hit detection.**

## Healing simulation

`/actionlens sim` saves your stats as a "profile" and lists healing and barrier amounts calculated from it. You can look back at the values for an earlier gear set without changing back into it.

{{< steps >}}
1. **Capture your stats**  
   Wear the gear you want to check and press "Capture stats". Your job, effective level, stats, sync, food and similar conditions are saved.
2. **Look through the list**  
   You get the healing and barrier actions available at that level. Click a row for critical values and the conditions used.
3. **Try other conditions**  
   You can calculate values with a different party role bonus. The rule for this is unverified, so the results are marked as provisional.
{{< /steps >}}

### Comparing gear

Capture a second gear set and choose it under "Compare with (B)" to see two profiles, A and B, side by side. This example uses made-up stats.

| Action | A: more Determination | B: more Mind | Difference | Change (approx.) |
|---|---|---|---|---|
| Cure II | 62.11k | 63.01k | +0.90k | +1.4% |
| Medica III (total) | 89.78k | 91.09k | +1.31k | +1.5% |
| Asylum (total) | 79.62k | 80.78k | +1.16k | +1.5% |

*Estimates for a level 100 White Mage, assuming 6500 Mind and 2800 Determination for A, and 6620 Mind and 2700 Determination for B, with everything else equal. This is not gear advice.*

Only profiles with the **same job and the same effective level** can be compared. If other conditions differ, such as food or sync, ActionLens warns you that the difference may not come from gear alone. Differences are between the midpoints of the non-critical estimates, not between expected values.

### Sync reproduction guide

In high-end duties, level and item level sync change your stats. Choose an Ultimate, Criterion or Savage Criterion duty in the "Sync guide" and it lists **places that may give the same sync and are easier to enter for a capture**, with suggested Duty Finder settings.

- Candidates come from matching conditions in the game data. Places that have actually been checked are shown separately
- Matching sync does not guarantee matching stats. They are treated as unverified until compared with values inside the target duty
- The guide only shows information. It does not operate the Duty Finder

### Sharing profiles

Profiles can be shared as JSON through the clipboard, one at a time or several at once. When importing, you review the contents and choose which profiles to save.

> [!NOTE] What is shared
> Shared data includes stats, job, level, race, conditions such as sync and food, and the **name** and capture time of each profile. Character names and player IDs are not recorded. The names you give your profiles are shared as they are, so check that you have not put a character name in them.

## Settings and commands

Open the settings with `/actionlens`. At the top you can turn the tooltip information on or off and choose the display mode and language (Auto, Japanese or English).

| Tab | What you can do |
|---|---|
| Display | Choose whether to show area figures, estimated healing, speed-adjusted potency, application delay, countdown timing, movement skills and more |
| Detailed view | Choose whether to align values, and whether to show the calculation basis, detailed conditions, supplementary notes and glossary |
| Legend | See what the colors and symbols mean |
| Glossary | See what the terms in tooltips mean |
| Manage settings | Copy, load or reset all settings, with a review of what will change before you apply it |
| Developer | See the list of commands. Left-click a command name to copy it |

If you are not sure, keep the defaults. If there is too much information, turn off what you do not need on the Display tab. If you want to know the reasons, switch to Detailed.

| Command | Purpose |
|---|---|
| `/actionlens` | Open or close the settings window |
| `/actionlens preview` | Open or close the area preview |
| `/actionlens world` | Toggle the world display (only out of combat and outside duties) |
| `/actionlens sim` | Open or close the healing simulation |
| `/actionlens json` | Copy diagnostics for the last action (for bug reports) |
| `/actionlens dump` | Write the last tooltip strings to the log (for developers) |
| `/actionlens timing` | Open the timing window (for developers) |

## How reliable are the numbers?

ActionLens keeps different kinds of numbers apart.

| Type | Examples in ActionLens |
|---|---|
| Theoretical | Totals from description potency, speed-adjusted potency, single-target and AoE comparisons, relative potency |
| Estimated | Healing and barrier amounts calculated from stats |
| Measured | Application delay, movement skill times, some tick counts, and the times behind the countdown timing |
| Unverified | Some dimensions such as line width, the stat behind physical jobs' HoTs, the speed adjustment of actions shown as "on hold", how much a barrier really absorbs, and anything marked as unverified |

There are other limits too.

- Whether the areas match the actual hit detection has not been measured
- Only representative actions of each feature have been checked in the game. Some combinations, including the English display and the cross hotbar, are unverified
- PvP actions are not covered
- Version 0.2.0.0 targets game version 2026.11.25 and Dalamud API 15

## Questions you may have

{{< faq q="Can I see the tooltip information during combat?" >}}
Yes, the tooltip information is shown in combat too. What you cannot use in combat is the world display, which draws areas over the game view.
{{< /faq >}}

{{< faq q="Can it show enemy attack areas or telegraphs?" >}}
No. It covers only the actions you use yourself, and enemy attacks are out of scope. It does not use actions or select targets for you either.
{{< /faq >}}

{{< faq q="Where do I report a problem?" >}}
Please use [GitHub Issues](https://github.com/ungeho/ActionLens/issues). Include the ActionLens version, job, level and action name, and if possible the output of `/actionlens json`. Before attaching an image, check that it does not show character names or chat. Please do not send reports to the Dalamud or XIVLauncher developers.
{{< /faq >}}

{{< faq q="Can I use it together with SimpleLens?" >}}
You can keep both installed. They use the same tooltip, so [SimpleLens](/en/posts/simplelens-intro/) stops its own display automatically while ActionLens is enabled, and resumes when you disable ActionLens.
{{< /faq >}}

## About development

ActionLens is a personal project written in C# with AI assistance. It is licensed under AGPL-3.0-or-later.

Areas and potencies come from the game data and descriptions. Where the data is not enough, the value was measured, or it is shown as unknown. Calculations live in a part that does not depend on the game, so the display of many actions can be checked with automated tests. How each number was obtained, and what is still unverified, is recorded in the repository's [development notes](https://github.com/ungeho/ActionLens/blob/main/docs/%E9%96%8B%E7%99%BA%E8%A8%98%E9%8C%B2.md) (in Japanese).

## Closing

Start with the job you usually play and hover over an AoE action you use often. You may find that the target count you had in mind is different at your current level. If you play a tank or melee job, try comparing the start and end times of your usual gap closers.

I hope it helps when you are getting back into a job, checking your actions under level sync, or getting a feel for your healing.

{{< linkcard
  url="https://github.com/ungeho/ActionLens"
  title="ActionLens"
  desc="A Dalamud plugin that adds area, potency and healing notes to FFXIV action tooltips."
  meta="Dalamud Plugin"
/>}}
