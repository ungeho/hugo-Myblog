+++
title = "ActionLens: See the Area, Potency and Healing of Your FFXIV Actions in the Tooltip"
date = 2026-12-23T17:00:00+09:00
draft = false
description = "A guide to ActionLens, a Dalamud plugin for FFXIV. It adds area figures, AoE break-even target counts, damage- and heal-over-time totals and estimated healing to action tooltips. Covers installation, settings, the area preview and the healing simulation."
summary = "A guide to ActionLens, a Dalamud plugin for FFXIV. It adds area figures, AoE break-even target counts, damage- and heal-over-time totals and estimated healing to action tooltips. Covers installation, settings, the area preview and the healing simulation."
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
The content was checked against the source code, README and development notes of the first public version (0.1.0.0), released on December 23, 2026.
{{< /ai_translation_notice >}}

{{< summary title="Quick Summary" >}}
- `ActionLens` is a Dalamud plugin that adds area figures, potency comparisons and estimated healing to FFXIV action tooltips
- Hover over an action to see how many targets make an AoE worthwhile, or roughly how much a heal restores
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

You can work all of this out or look it up. But doing so again every time level sync changes your actions, or whenever you return to a job after a break, gets tedious.

So I made a plugin that **puts the information you need right where you are already looking**. The goal is to make actions easier to understand. It does not play for you or tell you which button to press next.

> [!NOTE] About the images in this article
> There are no in-game screenshots in this article. Every image is one of the following, as noted in its caption.
>
> - **Rendered sample**: output from the plugin's own drawing code, run outside the game
> - **Illustration**: a figure made for this article

## Installation

You need [XIVLauncher](https://goatcorp.github.io/) with Dalamud enabled. ActionLens is installed from a custom plugin repository.

{{< section_label tone="blue" >}}Repository URL{{< /section_label >}}

```text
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
5. **Application delay**: roughly how long the effect takes to apply after use. By default this appears only for important actions, so for Afflatus Misery you need to change the setting
6. **Area figure**: the shape, and where you and the target are

Not every line appears every time. Only what applies to the action, and what there is data for, is shown.

### Three display modes

You can choose how much to show.

| Mode | Good for |
|---|---|
| Normal | Everyday use, with short conclusions (default) |
| Detailed | Conditions, evidence and multipliers for each target count |
| Developer | Investigating problems; shows internal data as well |

For the same Afflatus Misery, the Detailed mode adds information such as this:

| Added information | For Afflatus Misery |
|---|---|
| Range | 25y |
| Relative potency | 9.33×, 7.00×, 6.22×, 5.83×, 5.60× (1 to 5 targets) |
| Conditions | Number of enemies hit, and that values are theoretical |
| Evidence | Which records the application delay comes from |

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
> Comparisons are **theoretical values based only on the potency in the descriptions**. AoE actions are assumed to hit every enemy in the stated count. Buffs, additional effects, resource generation and how often a cooldown is available are not included. The result does not guarantee an optimal rotation. Treat it as one piece of information.

## Totals for falloff, multiple hits and effects over time

ActionLens does the arithmetic you would otherwise do in your head.

| Type | Example | Total shown |
|---|---|---|
| Falloff | Shoha | 640, then 384 each; total 1024 with 2, 1408 with 3 |
| Multiple hits | Dream Within a Dream | 540 (180 × 3 hits) |
| Damage over time | Dia | 935 (85 initial + 85 ×10 ticks) [assumed] |
| Heal over time | Medica III | 1125 (250 initial + 175 ×5 ticks) [assumed] |
| Placed heal | Asylum | 990 (110 on placement + 110 ×8 ticks) [measured] |

For effects over time, the thing to watch is the **number of ticks**. Descriptions give only a duration, and the actual number of ticks can vary by action. A mark therefore shows where the number comes from.

{{< term_card term="Marks for the number of ticks" tone="mint" >}}
- **[measured]**: counted in the game
- **[published]**: taken from published material, not verified in the game
- **[assumed]**: worked out from the duration, assuming one tick every 3 seconds
{{< /term_card >}}

Totals assume the effect runs to the end. If the enemy dies or leaves the area early, you get less.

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

The calculation uses **provisional coefficients** based on in-game measurements. It supports effective levels 70–79, 90 and 100, and shows no estimate at other levels. If an untested condition is involved, the value is marked `[unverified conditions]`.

## Time between use and effect

There is a short gap between pressing a button and the damage or mitigation taking effect. ActionLens shows approximate times for actions that could be measured.

{{< gallery columns="3" >}}
{{< term_card term="Application delay" tone="yellow" >}}
Tomahawk  
`Application delay: about 0.71s`  
`To land at 0: use at about 0.8s left`
{{< /term_card >}}
{{< term_card term="Defense timing" tone="blue" >}}
Reprisal  
`Defense delay: about 0.62-0.67s (first enemy)`
{{< /term_card >}}
{{< term_card term="Movement skills" tone="lavender" >}}
Primal Rend  
`starts about 0.72s / ends about 1.09s (reference value)`
{{< /term_card >}}
{{< /gallery >}}

- **Application delay** is the difference between the times at which ACT logs record the action and its effect. By default it appears only for tank ranged attacks and defensive actions. You can change it to "All measured actions" or "Hidden".
- **To land at 0** is a reference for landing a tank's ranged attack exactly when the countdown reaches zero. It covers four actions. It was measured on a single network connection, so expect some difference in yours.
- **Defense timing** is when mitigation starts working. Some actions work as soon as the game accepts the use, others slightly later, and the tooltip tells them apart.
- **Movement skills** show when movement starts and ends, and where you stop. 28 actions have been measured.

> [!CAUTION] Leave yourself a margin
> All times are approximate and come from the environment they were measured in. They do not guarantee that a last-moment mitigation will work. Actions that have not been measured show nothing.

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
| Default | Standard for the world display | **Off** (choice not saved) |
| Slopes and stairs | Not followed | Followed, except steep surfaces |
| Walls, characters, UI | Drawn in front | Hidden behind |
| Verification | Display checked in game | Only basics checked in game |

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

| Action | A: more DET | B: more MND | Difference | Change (approx.) |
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
| Display | Choose figures, estimated healing, delays and movement skills |
| Detailed view | Choose alignment, evidence, conditions and notes |
| Legend | See what the colors and symbols mean |
| Glossary | See what the terms in tooltips mean |
| Manage settings | Copy, load or reset settings, with a review first |
| Developer | See the commands; left-click a name to copy it |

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
| Theoretical | Potency totals, single-target and AoE comparisons |
| Estimated | Healing and barrier amounts calculated from stats |
| Measured | Application delay, movement times, some tick counts |
| Unverified | Line widths, barrier absorption, anything marked unverified |

There are other limits too.

- Whether the areas match the actual hit detection has not been measured
- Only representative actions of each feature have been checked in the game. Some combinations, including the English display and the cross hotbar, are unverified
- PvP actions are not covered
- The first version targets game version 2026.11.25 and Dalamud API 15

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

## About development

ActionLens is a personal project written in C# with AI assistance. It is licensed under AGPL-3.0-or-later.

Areas and potencies come from the game data and descriptions. Where the data is not enough, the value was measured, or it is shown as unknown. Calculations live in a part that does not depend on the game, so the display of many actions can be checked with automated tests. How each number was obtained, and what is still unverified, is recorded in the repository's [development notes](https://github.com/ungeho/ActionLens/blob/main/docs/%E9%96%8B%E7%99%BA%E8%A8%98%E9%8C%B2.md) (in Japanese).

## Closing

Start with the job you usually play and hover over an AoE action you use often. You may find that the target count you had in mind is different at your current level.

I hope it helps when you are getting back into a job, checking your actions under level sync, or getting a feel for your healing.

{{< linkcard
  url="https://github.com/ungeho/ActionLens"
  title="ActionLens"
  desc="A Dalamud plugin that adds area, potency and healing notes to FFXIV action tooltips."
  meta="Dalamud Plugin"
/>}}
