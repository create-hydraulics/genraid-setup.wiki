# Included Plugins

GenRaid Setup is built on the following plugins. This page lists what each one does inside your server so you know what you are looking at if you ever open a config file.

## Core Gameplay

| Plugin | What It Does |
|---|---|
| GenSteal | The core generator and base raiding plugin. Handles tokens, generators, raiding, rebirths, teams, and in-game events. |
| VoidGen | Generates the void world used for the arena. |
| FastAsyncWorldEdit | Used to build and edit the arena efficiently. Not required for day to day server operation once the map is built. |

## Protection and Security

| Plugin | What It Does |
|---|---|
| WorldGuard | Powers the region protection system, including the spawn pillar, drop grid, and arena zones. |
| WorldGuardExtraFlagsPlus | Extends WorldGuard with additional flags, used to protect core map blocks while still allowing raiding materials to be placed and destroyed. |
| AvAAntiCheat | Anti-cheat protection against common exploits and unfair advantages. |
| ClearLag | Clears unnecessary entities and items periodically to keep server performance stable. |

## Ranks, Punishment, and Chat

| Plugin | What It Does |
|---|---|
| LuckPerms | Powers the entire rank and permission system. See [[Ranks and Permissions|Ranks-and-Permissions]]. |
| LibertyBans | Powers the staff punishment system, including bans, mutes, warnings, and kicks. See [[Staff Punishment System|Staff-Punishment-System]]. |
| TAB | Controls the tab list, including rank sorting, header, and footer. |
| ChatGames | Runs automated chat games and activities. |
| InteractiveChat | Adds chat features such as hover previews and interactive elements. |
| InteractiveChat-PacketEvents | A required dependency for InteractiveChat. |

## Economy

| Plugin | What It Does |
|---|---|
| Vault | The standard economy bridge that other economy-related plugins connect through. |
| AxTrade | Powers direct player to player trading. |
| DailyRewardPRO | Handles daily login rewards. |

## Essentials Suite

| Plugin | What It Does |
|---|---|
| Essentials | Core server commands, such as homes, spawn, and messaging. |
| EssentialsSpawn | An addon for Essentials that manages spawn behavior. |
| EssentialsDiscord | Links your Discord server to in-game chat and events. |

## Leaderboards and NPCs

| Plugin | What It Does |
|---|---|
| PlaceholderAPI | Lets plugins pull live data from each other, such as showing a player's token count in a leaderboard. |
| ajLeaderboards | Builds and caches the leaderboard data shown on the podium. See [[Leaderboards and Podium NPCs|Leaderboards-and-Podium-NPCs]]. |
| FancyNpcs | Powers the NPCs at spawn, including the leaderboard podium NPCs and the character NPCs. |

## Version and Networking

| Plugin | What It Does |
|---|---|
| ViaVersion | Allows players on newer Minecraft client versions to connect. |
| ViaBackwards | Allows players on older Minecraft client versions to connect. |

## Where To Get Support For Each Plugin

If a plugin listed here is not working the way you expect and this wiki does not cover it, most of these plugins have their own public documentation or Discord support server. GenSteal specifically is supported directly by CogSparks, see [[Support]].
