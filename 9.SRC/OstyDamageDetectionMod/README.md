English | [中文](README.zh.md)

## 1\. Environment

This mod does not depend on any base mod. It supports release 0.111.1 and public beta 0.114.0. The core gameplay paths have been runtime-tested on both versions.

On game startup, the mod checks whether the "Fossil Stalker drain" and "Bowlbug imbalance" mechanics exist in the current game build; if a future version changes these mechanics so that they can no longer be found, the mod will automatically skip the affected part and only log a message, without errors or crashes.

For the supported versions 0.111.1 and 0.114.0, no code change is required. Future versions are not guaranteed to adapt automatically.

## 2\. Language Support

This mod is a pure logic modification and contains no text content, so it involves no localization and works identically across all language versions of the game.

## 3\. Effects

Modifies the logic of the Necrobinder's pet Osty absorbing damage:

- When an attack is fully absorbed by Osty (the player takes no damage), the Fossil Stalker no longer gains Strength from draining;
- When an attack is fully absorbed by Osty (the player takes no damage), the Bowlbug (Rock) correctly triggers Imbalance and is Dizzy on the following turn;
- When Osty is overwhelmed and the player actually takes damage, both monsters keep their original behavior (the Fossil Stalker gains Strength as usual, the Bowlbug does not become Dizzy);
- When there is no Osty (not summoned), both monsters behave exactly as in the original game.

This mod works by modifying two in-game mechanics (the drain check and the imbalance check). New monsters that use the same logic in the future will automatically inherit the corrected checks, but monsters designed with brand-new mechanics will require additional adaptation.

This mod does not modify any monster, card, or number, has no effect on saves, and reverts immediately when the mod is disabled.

## 4\. Impact (based on my understanding of the game)

Slightly boosts the overall strength of the Necrobinder, with almost no impact on game balance.

Specifically, in single-player A10 SL (save & load) runs, the Necrobinder still ranks 4th or 5th among the five classes;

It remains far behind the 3rd-ranked Regent, and extremely far behind the top two, the Ironclad and the Silent.

## 5\. Compatibility and Bugs

This mod is written with minimal dependencies and should normally be compatible with most mods. Core gameplay paths are runtime-tested on 0.111.1 and 0.114.0; later game versions are not guaranteed.

However, this mod does not guarantee compatibility with pirated, modified, mobile, old versions, or niche and secondary mods.

## 6\. Credits

This mod was made with Opencode (desktop) + DeepSeek V4 Flash (0731, GA). Thanks to Saint Liang.

Thanks to the Slay the Spire 2 dev team for their efforts in making modding easier for players.

## 7\. Open Source and Contact

Open source repository: https://github.com/Rim-World/STS2Mod-Osty-Damage-Detection-Modification

Feel free to leave your comments and feedback in the comment section.