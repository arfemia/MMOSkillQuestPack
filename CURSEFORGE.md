# MMO Skill Quest Pack

Adds a starter campaign to [MMO Skill Tree](https://www.curseforge.com/hytale/mods/mmo-skill-tree): Ranger Wren's eleven quests across the Emerald Wilds, and the Scarak Brood Queen, a world boss you place under the desert. [TO CONFIRM]

A free content pack. It needs MMO Skill Tree 2.0.0 or newer and Ziggfreed's CommonLib 3.0.0 or newer, on a Hytale Update 7 server.

[![Discord](https://img.shields.io/badge/Discord-Join%20Server-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/5NFdZsUxHZ) [![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/ziggfreed) [![Documentation](https://img.shields.io/badge/Docs-Read%20More-0ea5e9?style=for-the-badge)](https://mmo-skill-tree-docs.ziggfreed.com)

---

[![Host your own Hytale server with Kinetic Hosting](https://i.imgur.com/UHn3FzW.png)](https://billing.kinetichosting.com/aff.php?aff=1262)

---

## What it adds

- The Emerald Wilds campaign, eleven quests. Ranger Wren's camp sits beside the kweebec village: raise your first camp, hunt your supper, run Quartermaster Bramble's supply ledger, push back the trorks, stand the graveyard watch and prove yourself on Proving Day.
- Conversations with every quest giver that change as you go, with lore to ask about and a bite of camp bread from Wren if you ask nicely.
- A night arc for servers that also run [Kweebec Nightmare](https://www.curseforge.com/hytale/mods/kweebec-nightmares). After Proving Day, Wren starts hearing screams from the kweebec grove after dark. Two story quests and three daily contracts send you into the grove, and the Night Owl ladder hands over the Nightwarden set a piece at a time. Without the minigame, none of it appears.
- Gear you can only earn: Wren's Prospecting Pick, and the Nightwarden Longsword, Hood, Cuirass and Greaves on the game's dark Onyxium look. No recipes. No shop.
- **The Scarak Brood Queen**, a world boss for the Howling Sands. She fights in three phases, and her brood comes up out of the sand as she weakens. Everyone in the fight gets credit, and her loot is rolled for each of you by your share of it. A boss bar and a map marker track her. The server hears when she rises, and the fight keeps its own leaderboard. She rests one game day after she falls, then rises for the next party.
- Achievements: the Emerald Wilds capstone, Well Met for meeting every guide, and hunter ladders that count what you defeat in each zone, the Howling Sands included.
- Every quest pays skill XP sized to its zone.
- Every quest, conversation, achievement and item name in 9 languages.

Dunewalker Ashkar already stands at the desert's edge, though he has nothing to offer yet: his Howling Sands campaign comes in a later update.

## How it works

1. Finish MMO Skill Tree's own tutorial, and the Adventurer's Guide hands you Word from the Wilds.
2. Head east to Ranger Wren's camp beside the kweebec village and press F on her.
3. Each quest tells you what it needs and tracks it as you go. A finished campaign quest waits in your quest log until you collect it, so a full bag never costs you a reward.
4. The quest givers stand once per world for everyone, and each player runs the campaign on their own quest log.

## For server owners

- Nothing to place for the campaign. The quest givers stand on their own.
- Don't want one of them? Switch their placement off on the NPC Placements screen in `/zigadmin`, or find it with `/mmonpc list` and run `/mmonpc disable` on it. It goes at once and stays gone, and `/mmonpc enable` brings it back.
- The Brood Queen is yours to place, once per world. In creative with builder tools, `/prefab load MMOSkillQuestPack/Sands_Brood_Queen_Spawners` puts her arena in your clipboard. Place it where the fight belongs, stand on it and run `/zigencounter spawn Sands_Brood_Queen_Encounter`. The fight is saved with the world. Fight her in adventure mode, since a creative player doesn't count toward the fight.
- Switch her off, or change how long she rests, in `mods/ziggfreedcommon/encounters.json`.

## Make your own quests

The questlines are plain pack files. A new quest is one small file that names what to do and who hands it out. A whole family of similar quests is one file with a row per member, and a new quest giver is one more file. The pack's repository has the authoring notes, including how to branch a conversation and keep an objective to one zone.

## Install

1. Install MMO Skill Tree 2.0.0 or newer and Ziggfreed's CommonLib 3.0.0 or newer.
2. Drop `MMOSkillQuestPack-1.0.0.zip` into your server's `Mods/` folder, alongside them.
3. Start the server. The campaign and its quest givers are on by default.

---

## Links & Support

[![MMO Skill Tree](https://img.shields.io/badge/CurseForge-MMO%20Skill%20Tree-F16436?style=for-the-badge&logo=curseforge&logoColor=white)](https://www.curseforge.com/hytale/mods/mmo-skill-tree) [![Get Pro Edition](https://img.shields.io/badge/Get%20Pro%20Edition-F59E0B?style=for-the-badge)](https://mmo-skill-tree-docs.ziggfreed.com/commercial)

Questions or suggestions? Join the [Discord](https://discord.gg/5NFdZsUxHZ) or leave a comment!

Patch notes are on [GitHub](https://github.com/arfemia/MMOSkillQuestPack/tree/main/patch-notes). [TO CONFIRM]

**Support Development:** [Ko-fi](https://ko-fi.com/ziggfreed)

Made by Ziggfreed, by [Wintergreen Solutions LLC](https://wintergreen-solutions.com).

_MMO Skill Tree is not affiliated with Hypixel Studios or Hytale._
