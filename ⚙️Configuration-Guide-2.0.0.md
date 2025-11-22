<details> <summary>🚀 Documentation for versions 2.x.x or above (WIP)</summary>

## Introduction
Voiceless Survival **2.0.0** introduces a fully reworked detection system, giving you complete control over how mobs react to **your voice** and **in-game sounds**.  
The system is now more **modular**, **flexible**, and **highly configurable** through a combination of **JSON** and **TOML** files.

## Configuration Files Overview

- **entities_voices.json** -> Defines how each mob reacts to the player's **voice** (detection range, reaction thresholds, reaction speed).
- **generalsounds.json** -> Controls mob reactions to **general in-game sounds**, such as footsteps, block interactions, ambient noises, and more.
- **gunfire.json** -> Customizes reactions to **gunfire sounds** from TACZ and supported weapon mods.
- **voices.toml** -> Contains **global settings** for voice detection (whisper mode, sneaking behavior, storm effects, armor modifiers, debug options).
- **sounds.toml** -> Applies **global modifiers** on top of sound groups (weather effects, TACZ sounds, silenced weapons, etc.).

All configuration files are stored in:  
**`config/ezvcsurvival/`**

### In-Game Editing
All configs can be edited and reloaded directly in-game using:
/ezvcsurvival config

Wiki updates will follow when possible.  
</details>