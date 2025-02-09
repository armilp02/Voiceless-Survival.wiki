# Configuration Guide

## Introduction
Voiceless Survival lets you change how mobs react to your voice and game sounds. You can control this with two files: **sounds.toml** and **voices.toml**. These files are in the **config/ezvcsurvival/** folder.

This guide explains step by step how to set up these files so you can customize your gameplay experience.

---

## Voice Settings (**voices.toml**)
This file decides how mobs and animals react to your voice. If you talk loudly, mobs might detect you faster, but if you whisper, they may have a harder time hearing you.

### How Mobs React to Your Voice
You can change three main things:
- **Speed**: How fast the mob moves when it reacts to your voice.
- **Range**: How far away the mob can hear you.
- **Threshold**: How easily the mob can hear you.

- **Where to set this:** `mob_voice_configs`
- **Format:** `mob_id=speed=VALUE,range=VALUE,threshold=VALUE`

Example:
```ini
minecraft:zombie=speed=1.5,range=20,threshold=-40.0
minecraft:skeleton=speed=1.2,range=15,threshold=-35.0
```

#### **What is the Threshold?**
- A **higher threshold** (e.g., `-10`) makes it **harder** for mobs to hear you.
- A **lower threshold** (e.g., `-120`) makes mobs **hear you more easily**.

### How Animals React to Your Voice
Animals usually **run away** when they hear you.

- **Where to set this:** `animal_voice_configs`
- **Format:** `animal_id=speed=VALUE,range=VALUE,threshold=VALUE`

Example:
```ini
minecraft:cow=speed=1.5,range=15,threshold=-45.0
minecraft:pig=speed=1.2,range=5,threshold=-45.0
```

### Whisper Settings
If you **whisper**, mobs will have a harder time detecting you.

- **Where to set this:** `whisper_configs`
- **Options:**
  - `whisper_range_multiplier`: Reduces how far mobs hear whispers.
  - `whisper_speed_multiplier`: Reduces how fast mobs react to whispers.

Default values:
```ini
whisper_range_multiplier=0.5
whisper_speed_multiplier=0.8
```

### Extra Settings
These settings change how well mobs hear you in certain situations.

- **Where to set this:** `misc_config`
- **Options:**
  - `thunder_range_multiplier`: Mobs hear you **less** during thunderstorms.
  - `sneaking_range_multiplier`: Mobs hear you **less** when sneaking.

Default values:
```ini
thunder_range_multiplier=0.5
sneaking_range_multiplier=0.5
```

---

## Sound Settings (**sounds.toml**)
This file controls how mobs react to different game sounds, like breaking blocks or firing a gun.

### Sound Groups
Sound groups let you **group different sounds together** so mobs react to them the same way.

- **Where to set this:** `sound_groups`
- **Formats:** `group_name=speed=VALUE,range=VALUE,sound1,sound2,...` `group_name=sound1,sound2,sound3,...`

Example:
```ini
wood_sounds=speed=1.0,range=1.0,block.wood.break,block.wood.hit,block.wood.place
animal_hurts=entity.cow.hurt,entity.pig.hurt
```

### How Mobs React to Sounds
You can control how different mobs react to specific sounds. If a zombie hears wood breaking, it might move towards the sound.

- **Where to set this:** `mob_sound_reactions`
- **Format:** `mob_id=speed=VALUE,range=VALUE,groups=group1,group2`

Example:
```ini
minecraft:zombie=speed=1.5,range=20,groups=wood_sounds,animal_hurts
minecraft:cow=speed=1.8,range=16,groups=animal_hurts
```

### Weapon Sound Effects
Some **weapons make mobs react differently** to sounds. **This setting only works in Minecraft versions 1.18.2, 1.19.2, and 1.20.1 if you have the [TACZ](https://www.curseforge.com/minecraft/mc-mods/timeless-and-classics-zero) mod installed.** If TACZ is not installed, this setting **will not work**.

- **Where to set this:** `gun_type_modifiers`
- **Format:** `gunType=speedMultiplier,rangeMultiplier`

Example:
```ini
pistol=1.2,3.8
sniper=1.5,8.0
rifle=1.3,6.5
shotgun=1.4,4.8
smg=1.2,3.0
rpg=1.8,10.0
mg=1.5,4.0
```

### What Does This Mean?
- A **pistol** will increase a mob’s speed by **1.2x** and increase how far they hear the sound by **3.8x**.
- A **sniper** will make mobs react even more, increasing their speed by **1.5x** and their hearing range by **8.0x**.
- A **shotgun** will also have a strong effect, making mobs react **1.4x faster** and hear from **4.8x farther**.

If you **don’t have the TACZ mod installed**, this section will have **no effect** on the game.

