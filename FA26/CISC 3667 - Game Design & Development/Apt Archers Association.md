# Game Design Document

---
## 1. Game Overview and Concept

**Apt Archers Association** is a quest mod for _The Elder Scrolls V: Skyrim Special Edition_, built with the Skyrim Creation Kit and Papyrus scripting.

When the player's Archery skill reaches **30**, a courier finds them with a mysterious note. Reading it leaves behind the **Whispering Scroll**, which transports the player to **Whistling Crag**, a sealed stone chamber. There they wake in front of **Hedrin Clay**, a hooded man calmly eating at a table, who invites them to compete in an archery trial.

The trial has **three shooting ranges** of increasing difficulty. The player is scored on how few arrows they need to hit every target. At the end, Hedrin judges their performance and rewards them with gold, a unique enchanted bow, or both, before sending them back to Skyrim with a **Parchment of Return** (An item to send them back to base game). The player arrives outside the Abandoned Shack, where the Dark Brotherhood questline usually begins.

**Core concept:** a short, self-contained skill challenge that rewards the player for something they have been doing all game (using a bow), wrapped in a mystery that hints at something darker.

**Narrative role:** the mod is a prequel to a planned later mod in which the Dark Brotherhood recruits a particularly skilled archer. The contest is their way of finding that archer. The player is never told this directly; it is suggested through the tone, the setting, and the exit location.

**Platform and requirements:**

- Windows PC
- Skyrim Special Edition (Dawnguard and Dragonborn DLC, included with every copy of SE)
- A mod manager (Mod Organizer 2 or Vortex)
- SKSE (Optional; Skyrim script extender) 

---
## 2. Target Audience

- **Skyrim Special Edition players on PC** who use mods.
- **Players with archery-focused characters** (stealth archers, rangers, hunters). These are some of the most common builds in Skyrim, so the trigger reaches a large share of players naturally.
- **Mid-game players.** Archery 30 is usually reached within the first several hours of play, so the reward (a strong bow and gold) arrives when it is still meaningful.
- **Players who enjoy side content and mysteries**, especially fans of the Dark Brotherhood questline, who will recognise the hints and the exit location.
- **Players who like a skill test.** The contest rewards real aiming ability rather than character stats: enchantments and damage do not affect the score.

---
## 3. Core Gameplay and Game Systems
### Core loop
1. Talk to Hedrin and receive a key.
2. Unlock the next range's gate.
3. Hit all five targets using as few arrows as possible.
4. Return to Hedrin for the next key.
5. After the third range, receive a verdict and reward based on the total score.
### Game systems

| System                   | What it does                                                                         | How it is built                                                                                                         |
| ------------------------ | ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| **Trigger**              | Starts the quest when Archery reaches 30                                             | Checks players archery level every time game issues a level up in archery skill.                                        |
| **Courier delivery**     | Brings the note to the player wherever they are                                      | Skyrim's vanilla courier system, delivering a quest alias                                                               |
| **Note → scroll**        | Reading the note turns it into the teleport scroll                                   | `OnRead` event on the note's quest alias; the stage script removes the note and adds the scroll                         |
| **Teleport and wake-up** | Moves the player to Whistling Crag with a fade-out, a black hold, and a slow fade-in | Custom magic effect script (`ActiveMagicEffect`) using `MoveTo`, `FadeOutGame` and control locking.                     |
| **Host NPC**             | Hedrin sits, eats, greets the player, and gives out keys                             | Custom actor, AI _Eat_ package on a navmeshed chair, an on-load sit script, a greeting Scene, branching dialogue        |
| **Scoring**              | Counts every arrow fired and every unique target hit during the active range         | `AptArchAssocContestScript` (quest script), a player alias using `OnPlayerBowShot`, and target activators using `OnHit` |
| **Progression**          | Locks each range until the previous one is done                                      | Key items, locked gates, and quest stages that activate each range                                                      |
| **Results and rewards**  | Picks Hedrin's verdict and reward from the final score                               | A Global Variable holding the score, dialogue conditions on it, and a `GiveReward()` function                           |
| **Endings**              | Win, refuse, or attack                                                               | Stage 80 (complete), stage 200 (refused, failed), stage 250 (attacked, failed)                                          |

### 8 Development Concepts: 

| #   | Concept                                   | How it is demonstrated                                                                                                                      | Implementation                                                                                                             |
| --- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| 1   | **Player input / meaningful interaction** | The player chooses whether to stay or leave, how to answer Hedrin, bow or gold, and whether to attack him. Each choice changes the outcome. | Branching dialogue with linked topics, an exit branch (stage 200), reward-choice topics, and a combat-triggered fail path. |
| 2   | **Dynamic / autonomous behaviour**        | The courier seeks out the player; Hedrin eats, speaks unprompted, and fights back if attacked.                                              | Story Manager event, courier system, AI _Eat_ package, on-load script, Scene, ranged combat style.                         |
| 3   | **Game logic and state management**       | The contest tracks the active range, hits, and arrows, and converts them into a score that drives the quest.                                | Quest script variables, quest stages (10–80, 200, 250), dialogue conditions on stage and score.                            |
| 4   | **Interaction between game elements**     | Targets report hits, the quest counts them, stages change, Hedrin's dialogue reacts, and keys unlock gates.                                 | Hit detection, keys and locks, scroll effect, setting quest stages.                                                        |
| 5   | **Player feedback**                       | Every hit, range completion, and result is communicated to the player.                                                                      | On-screen notifications, journal entries, compass markers, tiered results dialogue, spell visuals and sounds.              |
| 6   | **Progression / difficulty**              | Targets get smaller and farther away; each range unlocks the next; the contest is gated by Archery 30.                                      | Target scale per range, distances, keys and gates, stage gating.                                                           |
| 7   | **User interface and navigation**         | Choices, objectives, markers, the formatted note, and messages guide the player.                                                            | Quest objectives with markers, dialogue prompts, book-tag formatting, item descriptions.                                   |
| 8   | **Persistence / data management**         | Progress, score, and rewards persist in the save; the contest runs once.                                                                    | _Run Once_ quests, stage history, saved script variables, a Global Variable for the score, inventory items.                |

## 4. Rules, Challenge, and Progression

### Rules

- There are **three ranges**
- The player must land an arrow on **every** target in the range.
- **Every arrow fired counts.** The fewer arrows needed, the better the score.
- Only the **first hit** on each target counts. Hitting the same target counts as an excess arrow.
- Any weapon that uses the Archery skill is allowed: bows, crossbows, and Bound Bow.
- Shots only count while a range is active, so practice shots between ranges are free.
### Challenge
- The challenge is **aim and efficiency**.
### Progression

| Range                      | Target size | Distance             | Purpose                                                      |
| -------------------------- | ----------- | -------------------- | ------------------------------------------------------------ |
| **Easy** (Short Range Key) | Large       | Close                | Teaches the rules with little risk                           |
| **Medium**                 | Smaller     | Medium               | Requires moving and aiming around obstacles                  |
| **Hard** (central gate)    | Smallest    | Far, with arrow drop | A true test; Hedrin claims nobody has ever been perfect here |

### Scoring and rewards
- The final score is **excess arrows**: total arrows fired across all three ranges, minus the 15 targets.

|Excess arrows|Hedrin's verdict|Reward|
|---|---|---|
|**0**|Perfect|Apt Archer's Bow **and** 5,000 gold|
|**1–2**|Among the best|Player chooses the bow **or** 4,000 gold|
|**3**|Fine archer|2,500 gold|
|**4+**|Lacking|1,000 gold|

Every completed run also gives the **Parchment of Return** (item to return to base game).
### Other endings
- **Refusing:** if the player says they want out, Hedrin hands them the Parchment of Return. The quest fails, with no reward.
- **Attacking Hedrin:** the quest fails immediately. The chamber has no exit and fast travel is disabled, so the player must defeat Hedrin and take the Parchment from his body to escape.

---

## 5. Important Design Decisions

- **A scroll instead of a meeting in Solitude.** The original plan sent the player to an inn in Solitude to meet the host. This was replaced with a note and a teleport scroll, which is more mysterious, fits the Dark Brotherhood tone, and keeps the player from wandering across the map.
- **The note becomes the scroll.** Originally the courier delivered both at once. Now the scroll only appears after the note is read. This guarantees the player reads the invitation, removes the problem of using the scroll too early, and creates a memorable moment.
- **Scoring by arrows instead of points against "competitors".** The first design compared the player's points to invented competitor scores. Counting arrows is simpler to understand, impossible to "farm", and directly measures skill. Hedrin explains that other chambers host their own trials, which covers why the player competes alone.
- **First hit only.** Each target counts once, so the player cannot win by shooting one target repeatedly. Wasted arrows still count, so spamming is punished.
- **Any Archery weapon counts.** Crossbows and Bound Bow are allowed because they level Archery. This respects different character builds.
- **A disenchantable reward.** The bow carries a unique enchantment, _Soul Paralysis_ (paralysis and soul trap). Players are encouraged to disenchant it and use the enchantment on their own weapons, so the reward lasts beyond the bow itself.
- **Cutting the permanent damage buff.** An early plan gave winners a toggleable 10% bow damage bonus. It was cut to keep the scope focused; the enchantment already provides a lasting reward.
- **Notifications as feedback.** On-screen messages were first added for debugging. They proved so useful for telling the player their hits had counted that they were kept and reworded for players.
- **The exit at the Abandoned Shack.** Sending the player to the place where the Dark Brotherhood questline begins ties the mod to its planned sequel.

---

## 6. UX, UI, and Accessibility

### User experience

- **Clear objectives at every step:** "Read the note", "Use the Whispering Scroll", "Speak with Hedrin", "Complete the first range", "Return to Hedrin"
- **Compass markers** point to Hedrin whenever the player needs to return to him.
- **Repeatable rules:** the player can ask "Come again?" as many times as they need.
- **No dead ends:** every path ends with the player able to leave (reward, refusal, or defeating Hedrin).
- **Self-paced:** the player can delay using the scroll for as long as they like.
### User interface
The mod works within Skyrim's existing interface rather than adding new menus:
- **Dialogue menu:** choices and Hedrin's lines.
- **Journal:** log entries describe what happened at each stage.
- **Book menu:** the invitation note, formatted with centred handwritten text.
- **Notifications:** "The trial begins.", "Target struck (3/5) – 4 arrows loosed", "All targets struck. Return to Hedrin.", and "The note crumbles to ash, revealing a scroll folded within."
- **Inventory:** item names and descriptions for the scrolls, keys, and bow.
### Accessibility
- All of Hedrin's lines appear as **subtitles**.
- Feedback uses **text as well as sound and visuals**, so players don't have to rely on hearing.
- **Any Archery weapon** works, including Bound Bow for magic-focused characters.

---

## 7. Visual and Level Design

### Whistling Crag
- A custom **interior cell** with a dark, enclosed atmosphere.
- **Central hub:** Hedrin sits at a table with bread, a candle and other junk.
- **Three locked gates** lead to the easy, medium and hard ranges. The gates block the view of the targets, so no range can be shot early.
- **Sealed space:** no doors out, and _Can't Fast Travel From Here_ is set, so the only exit is a scroll.

### Construction
- Built entirely from **base-game assets**
- **Lighting:** a dark-dungeon lighting template, warm candle and fire lights
- **Archery targets:** a custom Activator using the vanilla archery target model, scaled down for each harder range.
- **Navmesh:** generated and hand-cleaned so Hedrin can walk to his chair and move if attacked.

### Visual effects
- **The Whispering Scroll:** soul-trap hand effects, a purple Nocturnal casting light, a soul-trap body shader, a fade to black, and Dark Brotherhood door sounds while the scroll is held ready.
- **Hedrin:** an Imperial in a black hooded robe, carrying an Orcish bow, so he looks both mysterious and like an archer.
### Exit location
- The **Parchment of Return** places the player outside the **Abandoned Shack**, the site of the Dark Brotherhood's first quest.

---

## 8. Playtesting and Iteration
- Testing was done in game after nearly every change, using console commands to jump between quest stages and set the score. Each problem found led to a change. Some examples include:

| Problem found                                        | Cause                                                                 | Change made                                                                    |
| ---------------------------------------------------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| The quest never seemed to complete after teleporting | The completion message appeared during the loading screen             | Moved the stage change to **after** arrival, with a short delay                |
| Hedrin stood on top of his chair                     | The cell had **no navmesh**, so he couldn't use the chair             | Generated and cleaned a navmesh, and moved his starting position off the chair |
| Hedrin had an unnaturally dark head                  | Missing **FaceGen** data                                              | Exported his face data and moved the files into the mod folder                 |
| Reward tiers felt too forgiving                      | Thresholds were too wide                                              | Tightened them to 0 / 1–2 / 3 / 4+                                             |
| The quest-protected scroll couldn't be used          | Skyrim won't let quest items be consumed, and scrolls are consumables | Removed the quest-item flag from the scroll                                    |
| The scroll arrived together with the note            | The courier delivery still included the scroll                        | Changed the delivery so the scroll only appears after reading the note         |

**Ending tests:** each ending (all four reward tiers, both choices in the 1–2 tier, refusing, and attacking Hedrin) was tested separately by setting the quest stage and score from the console, then reloading between tests.

---

## 9. Development Reflection
- **What went well:** the full loop works from start to finish: the trigger, delivery, teleport, three ranges, scoring, rewards, and every ending. Building the scoring as one quest script that targets and the player both report to keep the logic in one place and made it easy to test.
- **What was difficult:**
    - Learning how to use creation kit--this is my first creation kit mod. Horrible software (imo...).
    - Understanding the difference between a base object and a placed reference, and when a script belongs on each.
    - Engine rules that only appeared in testing, such as quest items not being consumable and non-persistent items not receiving events.
- **What I learned:** how Skyrim quests are structured (stages, aliases, objectives, scenes, dialogue branches), how Papyrus events connect objects together, how AI packages and navmesh drive NPC behaviour, and how important it is to test in game after every change.
- **What I would do differently:** plan asset choices before building and set up a strict file workflow in Mod Organizer 2 from the start to avoid mod file confusion.
- **Future work:** AI-generated voice lines for Hedrin (ComfyUI / Qwen3-TTS using my own voice), further decoration of the ranges, and the planned Dark Brotherhood sequel. Fixing current mod narrative and scripting.
---
## 10. Sources and Assistance
### Tools
- **Skyrim Creation Kit** (Bethesda) with **Creation Kit Platform Extended (CKPE)**: building the cell, actors, quests, dialogue, and scripts.
- **Papyrus**: Skyrim's scripting language.
- **Mod Organizer 2**: mod management and testing.
- **SSEEdit (xEdit)**: converting the target objects and inspecting the plugin.
- **ComfyUI / Qwen3-TTS** (planned): AI voice generation using my own voice.
### Assets
- All models, textures, sounds, and music come from **Skyrim Special Edition and its DLC** (Bethesda Softworks). No external assets were used.
### References

- **Creation Kit Wiki** (ck.uesp.net): keyboard mapping, render window controls, and scripting reference.
- **Nexus Mods community guides and forums**: Creation Kit setup and quality-of-life tools.
### Assistance
- **Claude (Anthropic):** learning assistant. Explained Creation Kit workflows, helped debug problems found in testing, coding assistant in Papyrus scripts, provided test cases, and reminded of stuff to put in this document.
- **GPT-OSS via Odysseus:** Did nothing. I forgot about this.