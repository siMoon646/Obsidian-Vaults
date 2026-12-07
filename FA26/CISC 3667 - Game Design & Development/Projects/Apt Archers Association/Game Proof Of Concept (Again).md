# Title:

- **Apt Archers Association**

## Overview

- A Skyrim Special Edition mod.
- The player earns recognition for their archery skills in Skyrim and is invited to a minigame where they can earn rewards.

## Story and Narrative:

- Draft:
    - This mod is a prequel to a later mod where the faction "The Dark Brotherhood" is searching for a particularly skilled archer to recruit...
- The contest's host, **Hedrin Clay**, presents it as a friendly archery competition, but the setting (an ominous note, a whispering scroll, a hooded host in a sealed chamber, and an exit beside the Dark Brotherhood's Abandoned Shack) hints that something more sinister is watching.

## Level Design:

- The locations introduced in my mod will have small themes hinting at relations to the dark brotherhood such as light gore--bones...
- **Whistling Crag** (custom interior cell):
    - A central hub where Hedrin Clay sits at a table, eating, facing the spot where the player wakes up.
    - Three locked gates lead off the hub to the easy, medium and hard ranges.
    - The cell is sealed: no doors out and no fast travel. The only way out is a scroll.
- **Exit point**: outside the Abandoned Shack, where the base game's Dark Brotherhood questline begins.

## Art and Visual Design and Style:
- All visual assets are going to either be from the Skyrim: Special Edition base game or be created to be consistent with the existing style of the Skyrim: Special Edition base game.
## Audio Design:
- All music and sfx --> from the original Skyrim: Special Edition base game.
- Additional voice-lines --> AI generated via Qwen3-TTS, using my voice with remixing. (Still experimenting)
## Where to Access:
- GitHub and some mod-site mirrors like Nexus Mods.
## Abstract:
- When the player reaches level 30 in Archery, the courier NPC will seek out the player to hand them a note. Reading the note turns it into a scroll. Using that scrolls teleports the player to the Apt Archers Association's contest chamber (Whistling Crag). The player doesn't have to immediately attend, they may delay their attendance however long they want.
## Sequence of Events:
- Player reaches level 30 in Archery
- Courier NPC seeks out the player and hands them a note
- The player reads the note; it crumbles away and leaves behind the **Whispering Scroll**
- The player uses the scroll and is pulled through darkness to **Whistling Crag**, waking up in front of Hedrin
- Hedrin greets the player and explains the rules
    - The player may refuse ("You want out?" $\rightarrow$ "Yes"), receive an exit scroll, and leave. The quest fails.
- Hedrin gives the player the key to the easy range
- The player clears the easy range, returns to Hedrin, and receives the medium key
- The player clears the medium range, returns to Hedrin, and receives the hard key
- The player clears the hard range and returns to Hedrin for their results
- Hedrin gives a reward based on the player's score, plus a **Parchment of Return** (item to assist player in leaving the custom cell and go back to the base game).
- The player uses the parchment and arrives outside the Abandoned Shack
## Mechanics:
### Shooting Range:
- The shooting range will consist of three levels that subsequently increase in difficulty for landing projectile hits on targets.
- A range is complete once every target has been hit at least once.
- Each target only counts its **first** hit. Repeat hits don't count, but the arrow still does.
- **Scoring**: every arrow fired during an active range is counted. Fewer arrows = better score. The final score is the number of **excess arrows** (arrows fired minus 15 targets).
- Any weapon that levels Archery works: bows, crossbows, and Bound Bow spell.

#### Stage 1:
- The targets should be easy to hit and the targets should be sizeable.
#### Stage 2:
- The targets are at a medium distance and are smaller and harder to hit.
#### Stage 3:
- The targets are at a far distance and are the smallest, making them incredibly difficult to hit.
### Persisting Game Impact:
- The player receives a custom weapon that they can disenchant for a powerful, mod-unique enchant that they can place on their own weapons.
    - **Apt Archer's Bow**, enchanted with **Soul Paralysis** (paralysis + soul trap on hit).
## Outcomes:
- Perfect score (0 excess arrows):
    - They are rewarded with the custom bow and 5,000 gold
- Player places among the best (1–2 excess arrows):
    - They choose either the custom bow or 4,000 gold
- Fine archer (3 excess arrows):
    - 2,500 gold
- Lacking performance (4+ excess arrows):
    - 1,000 gold
- Completion of the minigame gives the **Parchment of Return** to leave Whistling Crag.
- Player refuses the contest:
    - Hedrin silently hands over an exit scroll. The quest fails. No reward.
- Player attacks quest Hedrin:
    - The quest fails. No reward.
    - Hedrin carries the exit scroll; the player must defeat him and loot it to escape.

## Development Concepts:

### 1. Player Input or Meaningful Interaction
- The player decides when to read the note and use the scroll, how to respond to Hedrin, whether to stay or leave, whether to pick the bow or the gold, and whether to attack Hedrin. Each choice leads to a different outcome.
- **Implementation**: branching dialogue built from player topics linked to one another, an exit branch that ends the quest (stage 200), reward-choice topics, and a fail path when Hedrin is attacked.

### 2. Dynamic or Autonomous Behavior
- The courier seeks out the player on their own. Hedrin walks to his chair, sits and eats, speaks to the player unprompted when they arrive, and fights back with a bow if attacked.
- **Implementation**: a Story Manager **Skill Increase** event node, Skyrim's courier system, an AI "Eat" package on a navmeshed chair, an on-load script that seats Hedrin, a greeting **Scene**, and a ranged combat style.

### 3. Game Logic and State Management
- The contest tracks the active range, hits per range, and arrows fired per range, and converts them into a final score.
- **Implementation**: the quest script (`AptArchAssocContestScript`) stores the active range, hit and shot counters and per-range arrow totals, and advances quest stages (10–80, 200, 250). Dialogue conditions check the quest stage and the score.

### 4. Meaningful Interaction Between Game Elements
- Targets, the player, the quest, Hedrin and the gates all affect one another: a hit on a target updates the score, finishing a range changes the quest stage, Hedrin's dialogue reacts to that stage, and his keys unlock the next gate.
- **Implementation**: each target's `OnHit` event reports to the quest script; a player alias counts every shot with `OnPlayerBowShot`; keys unlock gates; the scroll's magic effect sets quest stages and teleports the player.

### 5. Player Feedback
- The player is told the result of every action: each hit shows a message ("Target struck (3/5) - 4 arrows loosed"), each finished range shows "All targets struck. Return to Hedrin.", the journal and compass update, and Hedrin's final lines reflect how well the player did.
- **Implementation**: on-screen notifications from the quest script, quest objectives with compass markers, journal log entries, tiered results dialogue, and visual and sound effects on the scrolls (shader, screen fade, cast sounds).

### 6. Progression or Difficulty
- The three ranges get harder: targets become smaller and farther away. Each range has to be completed to unlock the next. The whole contest is only unlocked by reaching Archery 30.
- **Implementation**: target scale per range (0.81 → 0.55 → 0.41), increasing distances, a key and locked gate per range, and quest stages that gate each range (20 → 40 → 60).

### 7. User Interface and Navigation
- The mod works within Skyrim's existing interface, and I designed the content that appears in it: dialogue choices, journal objectives and entries, compass markers, the formatted note, item names and descriptions, and on-screen messages.
- **Implementation**: quest objectives with target aliases for compass markers, dialogue prompts, note text formatted with Skyrim's book tags (centred text, handwritten font), and custom item descriptions.

### 8. Persistence or Meaningful Data Managementnot
- Saving and loading is handled by the engine. What I designed is which data persists and how it is used: quest progress, the score, and the player's rewards all carry over in the player's save, and the contest can only be completed once.
- **Implementation**: "Run Once" quests, stage history, script variables saved with the game, a **Global Variable** (`AptArchAssocExcessArrows`) that stores the final score for the results dialogue, and reward items kept in the player's inventory.

## Likely Tooling of Mod:

## Runtime Expectations:

- Windows operating system
- Access to Skyrim: Special Edition (with the Dawnguard and Dragonborn DLC, included in every copy of SE)
- Modding software (Either Vortex launcher or Mod Organizer 2)

## Tech Stack:

- Papyrus:
    - Scripting language for Skyrim.
- Skyrim Creation Kit:
    - Basically the editor Bethesda used to build Skyrim's content. Visuals in this mod are likely to be entirely derived from the base game, just reordered and custom placed to create a new scene.
- Comfy UI:
    - AI-generating voice-lines
    - Probably inserting my own voice as data, just to avoid more licensing and ethical concerns.
    - Might be doing music, but the creation kit already has the base game's music in it.
- Claude:
    - Learning assistant
- GPT-OSS via Odysseus:
    - Coding Assistant