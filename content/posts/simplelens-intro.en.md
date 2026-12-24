+++
title = "SimpleLens: See the Shape and Combo Order of Your FFXIV Actions at a Glance"
date = 2026-12-25T00:00:00+09:00
draft = false
description = "A guide to SimpleLens, a Dalamud plugin for FFXIV. It replaces the long description in action tooltips with icons for the shape of an area attack, a suggested number of targets, and the order of a combo. Made for new and returning players, or anyone picking up a job after a break. Also explains how it differs from ActionLens."
summary = "A guide to SimpleLens, a Dalamud plugin for FFXIV. It replaces the long description in action tooltips with icons for the shape of an area attack, a suggested number of targets, and the order of a combo. Made for new and returning players, or anyone picking up a job after a break. Also explains how it differs from ActionLens."
categories = ["FFXIV"]
tags = ["FFXIV", "Dalamud", "SimpleLens", "AoE", "Tooltip", "Combo", "Action Area", "New Players", "Returning Players", "CSharp", "Personal Project", "AI-Assisted Development"]
series = ["Dalamud Plugins"]
showtoc = true
tocopen = true
math = false
ogImage = "/images/posts/simplelens/og-en.png"
+++

{{< portrait_image src="/images/posts/simplelens/icon.png" alt="SimpleLens icon: a magnifying glass with three red dots for enemies, and a handle shaped like an arrow" width="150" >}}

{{< ai_translation_notice source="/posts/simplelens-intro/" title="AI-assisted English edition" >}}
I developed `SimpleLens` with AI assistance, and AI also helped draft and translate this article.  
The content was checked against the source code, README and development notes of version 0.2.0.0.  
Version 0.2.0.0 adds [four red dots](#actions-for-4-or-more-enemies) for actions that need 4 enemies.
{{< /ai_translation_notice >}}

{{< summary title="Quick Summary" >}}
- `SimpleLens` is a Dalamud plugin that replaces the long description in FFXIV action tooltips with icons
- Hover over an action to see the shape of an area attack, roughly how many enemies it is for, and the order of a combo
- It is made for new players, returning players, and anyone picking up a job after a break
- Hold Shift to bring back the official tooltip
- If you want to study potency and healing in detail, [ActionLens](/en/posts/actionlens-intro/) is the better fit
{{< /summary >}}

{{< linkcard
  url="https://github.com/ungeho/SimpleLens"
  title="GitHub: ungeho/SimpleLens"
  desc="Source code, README, lists of supported actions and issue tracker (some documents are in Japanese)."
  meta="Repository"
/>}}

## Why I made it

When you start a new job, or come back to the game after a while, you probably want to know two things first.

- What shape is this area attack, and how many enemies is it for?
- Which button comes next in this combo?

The answers are in the tooltip description, or can be worked out from the potencies in it. But reading through potencies, additional effects and combo conditions for every action takes a lot of effort.

So I made a plugin that **shows just the first things you need, without any reading**.

> [!NOTE] About the images in this article
> There are no in-game screenshots in this article. The area and combo figures are output from the plugin's own drawing code, run outside the game.

## Icons instead of the description

To use it, **just hover over an action**.

![Comparison of the Total Eclipse tooltip. The left side has a long official description. The right side, with SimpleLens, has a circle with three red dots at the top right and a two-step combo below](/images/posts/simplelens/tooltip-en.png "Illustration. The area and combo figures were drawn with the plugin's own code")

The name, range, radius, recast time and so on stay as they are. Only the description changes.

SimpleLens replaces the description **only for area attacks and combos with a fixed order**. Everything else, such as healing and mitigation, always keeps the official tooltip.

### Area shape and number of targets

For area attacks, the shape appears at the top right of the tooltip. Red dots are enemies, and the green dot is you. A circle without a green dot is centered on the enemy.

![Examples of area icons. Expiacion: a circle on the target with one red dot. Ladonsbite: a cone with two. Flare: a circle on the target with three. Decimate: a circle on you with four](/images/posts/simplelens/areas-en.png "Rendered sample (made outside the game). Names and notes were added for this article")

**The number of red dots suggests how many enemies it takes to start using the action.**

| Red dots | Suggestion |
|---|---|
| 1 | Used normally even against a single enemy |
| 2 | From 2 enemies |
| 3 | From about 3 enemies (for groups) |
| 4 | From 4 enemies (at 3, it does not reach the single-target option) |
| None | Hard to give a number |

> [!IMPORTANT] The number of targets is a simple guideline
> It is not the result of strict optimization. It is based on the potencies in the descriptions, and does not change with buffs or other circumstances. The size of the shape and the angle of a cone do not represent actual dimensions either.

### Actions for 4 or more enemies

Four red dots appear only for **actions that fall short of the single-target option on 3 enemies and clearly beat it from 4**. For example, on a Lv. 100 Warrior, Fell Cleave has a potency of 580, while Decimate deals a total of 540 to 3 enemies and 720 to 4.

The number of dots follows your current level, including when level sync lowers it.

| Job | Action | Levels with four dots |
|---|---|---|
| Warrior | Steel Cyclone | 54–59 |
| Warrior | Decimate | 94–100 |
| Warrior | Chaotic Cyclone | 80–100 |
| Monk | Howling Fist | 54–73 |
| Reaper | Spinning Scythe, Nightmare Scythe | 94–100 |
| Summoner | Emerald Outburst | 72–73 |
| Summoner | Tri-disaster | 94–100 |

At other levels they show three. Actions whose number depends on conditions, such as an active effect, stay at three even if they sometimes need four or more enemies. The Paladin's Holy Circle is one example.

### Combo order

Combos with a fixed order are shown with icons and arrows. **The action you are looking at has a gold frame.**

![Examples of combos. Riot Blade is shown in a row of three steps. Maim branches into two next steps. Hunter's Sting has two options both before and after it](/images/posts/simplelens/combos-en.png "Rendered sample (made outside the game). In game, action icons replace the numbered squares")

- Combos of up to 3 steps are shown in full. Longer ones show the previous, current and next steps
- When the next step branches, the options are stacked vertically
- The display follows level sync and what you have learned, and leaves out actions you cannot use

Actions without a fixed order, such as those that become available by chance or under a condition, are not forced into a combo.

### Hold Shift for the details

The simplified display also hides additional effects, requirements and the level an action is learned at. To check them, **hold Shift and the official tooltip comes back**. Release it to return to the icons.

I suggest getting the general idea from the icons first, then holding Shift only for the actions you want to read about.

## Installation

You need [XIVLauncher](https://goatcorp.github.io/) with Dalamud enabled. SimpleLens is installed from the same custom plugin repository as ActionLens.

{{< section_label tone="blue" >}}Repository URL{{< /section_label >}}

```url
https://raw.githubusercontent.com/ungeho/MyDalamudPlugins/master/pluginmaster.json
```

{{< steps >}}
1. **Open the Dalamud settings**  
   Start the game with XIVLauncher and type `/xlsettings` in chat.
2. **Add the repository**  
   On the Experimental tab, paste the URL above under Custom Plugin Repositories, press the "+" button on the right, and save. Skip this step if you already added it, for example for ActionLens.
3. **Install the plugin**  
   Open `/xlplugins`, search for "SimpleLens" and install it.
4. **Check that it works**  
   Hover over an area attack or a combo action. If icons appear instead of the description, you are ready.
{{< /steps >}}

Updates also appear in `/xlplugins`. Disabling or removing the plugin restores the official tooltip.

> [!WARNING] Before you use it
> Dalamud and its plugins are not official FFXIV features. Use them at your own discretion and risk. Right after a game update, the plugin may not work, or its data may be outdated, until a new version is released.

## Settings

Type `/simplelens` in chat to open the settings. There are only three options.

| Option | Meaning |
|---|---|
| Use the simplified display | Turns everything on or off |
| Area icon | Shape and suggested number of targets |
| Combo order | The order of a combo |

The settings window follows your game client: Japanese on the Japanese client, and English on all others.

## How it differs from ActionLens

[ActionLens](/en/posts/actionlens-intro/), from the same series, also works with action tooltips, but it goes in the opposite direction. SimpleLens **removes information so you can understand quickly**. ActionLens **adds information so you can understand deeply**.

| | SimpleLens | ActionLens |
|---|---|---|
| Purpose | Get the idea of an action quickly | Study potency and area in detail |
| For | New players, returning players, anyone picking up a job after a break | Players who want the numbers and the reasons behind them |
| Official description | Replaced with icons | Kept, with analysis added |
| Number of targets | A simple guideline shown as dots | A calculated comparison that also covers different conditions |
| Combos | The order, with icons and arrows | Potency of AoE combos against single-target combos |
| Healing amounts and movement timing | Not covered | Covered |

SimpleLens is not a cut-down version of ActionLens. It is a separate plugin, and you can use either one alone.

> [!TIP] You can keep both installed
> Both use the same tooltip, so **SimpleLens stops its own display automatically while ActionLens is enabled**, and resumes when you disable ActionLens. You could use SimpleLens day to day, and enable ActionLens when you want to take a closer look.

{{< linkcard
  url="/en/posts/actionlens-intro/"
  title="ActionLens: See the Area, Potency and Healing of Your FFXIV Actions in the Tooltip"
  desc="For AoE break-even target counts, totals over time, estimated healing and the timing of movement skills."
  meta="Dalamud Plugins"
/>}}

## Coverage and current limits

- It covers 292 area attacks, and 163 combo actions across 15 jobs. The repository has full lists of [area attacks](https://github.com/ungeho/SimpleLens/blob/main/docs/%E7%AF%84%E5%9B%B2%E6%94%BB%E6%92%83%E3%81%AE%E5%AF%BE%E8%B1%A1%E4%B8%80%E8%A6%A7.md) and [combos](https://github.com/ungeho/SimpleLens/blob/main/docs/%E3%82%B3%E3%83%B3%E3%83%9C%E3%81%AE%E5%AF%BE%E8%B1%A1%E4%B8%80%E8%A6%A7.md) (in Japanese)
- Blue Mage and PvP actions are not covered
- Only representative actions have been checked in the game, on the Japanese client. **The English client, including the English settings window, has not been tested in the game**, nor have some UI scales and combinations with other plugins that change tooltips
- Version 0.2.0.0 targets game version 2026.11.25 and Dalamud API 15

## Questions you may have

{{< faq q="Does it tell me which button to press next?" >}}
No. It only shows the area of the action you hover over and the fixed order of its combo. It does not make suggestions based on the fight, and it never automates actions. It does not show enemy attack areas or telegraphs either.
{{< /faq >}}

{{< faq q="Some tooltips do not change. Why?" >}}
Actions that are neither area attacks nor part of a fixed combo keep the official tooltip. If no tooltip changes at all, check whether ActionLens is enabled, and whether "Use the simplified display" is turned on in `/simplelens`.
{{< /faq >}}

{{< faq q="Where do I report a problem?" >}}
Please use [GitHub Issues](https://github.com/ungeho/SimpleLens/issues), in English or Japanese. Include the SimpleLens version, job, level and action name, along with what you expected and what you saw. Before attaching an image, check that it does not show character names or chat. Please do not send reports to the Dalamud or XIVLauncher developers.
{{< /faq >}}

## About development

SimpleLens is a personal project written in C# with AI assistance. It is licensed under AGPL-3.0-or-later. The area shapes build on the research done for ActionLens. The target counts and combo orders were classified separately, with the aim of being clear to someone seeing them for the first time.

## Closing

Open the hotbar of a job you have not played for a while, and hover over each action in turn. Following the dots and arrows should be enough to remember the outline: this one for groups, and this order for a single enemy.

Once you are comfortable and start to wonder why it takes three enemies, look up the numbers with [ActionLens](/en/posts/actionlens-intro/).

{{< linkcard
  url="https://github.com/ungeho/SimpleLens"
  title="SimpleLens"
  desc="A Dalamud plugin that replaces FFXIV action tooltips with icons for area shape and combo order."
  meta="Dalamud Plugin"
/>}}
