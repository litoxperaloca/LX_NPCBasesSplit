<p align="center"><a href="https://github.com/litoxperaloca/LX_NPCBasesSplit"><img src=".github/img/portada.en.jpg" alt="NPC Bases Split. The map keeps filling up as you travel." width="100%"></a></p>

<p align="center">
  <a href="https://github.com/litoxperaloca/LX_NPCBasesSplit/archive/refs/heads/main.zip"><img src=".github/img/b-zip.en.svg" alt="Download ZIP"></a>
  <a href="https://steamcommunity.com/sharedfiles/filedetails/?id=3796483217"><img src=".github/img/b-orig.en.svg" alt="Original mod"></a>
  <a href="#mods"><img src=".github/img/b-todos.en.svg" alt="All LX mods"></a>
</p>

<div align="center">

**English** · [Español](README.es.md) · [Русский](README.ru.md)

`Project Zomboid B42.21+` · `v1.0.0` · `CC0` · [What's new](CHANGELOG.md)

</div>

# LX NPC Bases Split-Screen Fix

NPC Bases is already careful about multiple players - its loops walk every player and its handlers take a player number. What it never accounts for is two of them sharing one screen.

<table>
  <tr>
    <td width="33%" valign="top">New bases appear as you reach other towns.</td>
    <td width="33%" valign="top">Admin, Clans, Expansion and Weapons open on your own half.</td>
    <td width="33%" valign="top">Every window works with a gamepad.</td>
  </tr>
</table>

<h3><img src=".github/img/t-hace.en.svg" alt="What it does" width="100%"></h3>

- **Four windows, each on the right half of the screen.** Admin, Clans, Expansion and Defender Weapons were all measured and centred against the WHOLE game window, so in split-screen they straddled the divide or opened on the other player's half entirely. Each now opens inside the viewport of the player who asked for it. The Defender Weapons window turned up only because it shared a line of code with the Expansion one - it had the same bug and would otherwise have been missed.
- **Every window takes a gamepad.** They are ISCollapsableWindow panels full of buttons and lists: with a controller there was simply no way in. The d-pad walks the controls, A presses, B closes. It only engages for a player who actually has a pad assigned, and the window releases that pad the moment it closes or anything goes wrong - a window that keeps the controller would leave you unable to move, which is worse than no navigation at all.
- **Bases keep appearing as you travel.** This is the real reason the map stops feeling alive. NPC Bases counts its MaxBases cap across the WHOLE world: once six stand, no new base is ever founded again, however far you walk - and two players exploring burn that cap at twice the rate. The cap now counts only the bases NEAR you, so local density stays exactly what the author chose while the world behind you keeps its settlements. A world ceiling keeps a long game in check. It costs nothing: NPC Bases already skips any base whose chunk is not loaded.
- **New towns get settled promptly.** Walk into an area with no bases and the original still waits six game hours, then rolls a 35% chance: about seventeen hours on average before it even tries, which reads as the mod being switched off. While no base is near, that check drops to two hours. Every minimum distance the author set still applies, so nothing can appear on top of you.
- **Messages reach a player who is actually there.** The mod's notices went to "the player", which in split-screen is not deterministic and can be someone who is already dead. They now go to the first living local player. The fallback that decides "is this my character" compared against that same call, which quietly excluded player 2 altogether. And on a server, the ten-minute cleanup swept only around player 1, so whatever player 2 left behind stayed there for good.
- **Nothing of NPC Bases is redistributed.** Its files are read from your installed copy at load time, patched in memory and run from there. This mod always sits on top of whatever NPC Bases version you have, and ships none of its author's work. If NPC Bases updates and a snippet no longer matches, that patch is skipped with a note in console.txt and the original code runs unchanged.

<h3><img src=".github/img/t-instalar.en.svg" alt="Installing" width="100%"></h3>

**Needs:** [NPC Bases](https://steamcommunity.com/sharedfiles/filedetails/?id=3796483217), [Bandits](https://steamcommunity.com/sharedfiles/filedetails/?id=3268487204).

1. **Get the ZIP.** It is not on Steam yet: [download it here](https://github.com/litoxperaloca/LX_NPCBasesSplit/archive/refs/heads/main.zip), unzip it and copy the folder to your mods, as explained below. On Steam, subscribe to [NPC Bases](https://steamcommunity.com/sharedfiles/filedetails/?id=3796483217) and [Bandits](https://steamcommunity.com/sharedfiles/filedetails/?id=3268487204).
2. **Put LX below.** Under **Mods** in the main menu, enable them all and keep this one after NPC Bases and Bandits. `mod.info` already declares it. Enabling it once covers every player. Saves keep their own list: change it there too.

<details>
<summary><b>Installing by hand</b></summary>

1. Download [the ZIP](https://github.com/litoxperaloca/LX_NPCBasesSplit/archive/refs/heads/main.zip) and unzip it.
2. Rename the folder `LX_NPCBasesSplit-main` to `LX_NPCBasesSplit` and copy it into your mods folder:
   - Windows: `C:\Users\<you>\Zomboid\mods\`
   - Linux: `~/Zomboid/mods/`
   - macOS: `~/Library/Application Support/Zomboid/mods/`
3. The result must be `...\Zomboid\mods\LX_NPCBasesSplit\42\mod.info`. Start the game, open **Mods** and enable it.

</details>

<h3><img src=".github/img/t-opciones.en.svg" alt="Options" width="100%"></h3>

Main menu > Options > MODS > "LX NPC Bases Split": turn "bases that follow you" on or off, set what counts as near, the world ceiling, and whether new towns settle faster. The split-screen and gamepad fixes are always on and have nothing to configure.

### Notes

- **Nothing is installed inside NPC Bases' folder.** Each patch is matched against an exact snippet; if NPC Bases updates and a snippet no longer matches, that patch is skipped with a note in `console.txt` and its original code runs unchanged. 13 changes across 4 files, every patched file compiled before shipping.
- A summary of how many changes were applied is printed in `console.txt` at game start. Worth a look the first time you launch.
- **"Bases that follow you" is the only thing here that changes the original's balance**, and it is a setting you can switch off. Everything else is a correction: without it, those windows and messages were simply broken in split-screen. On a dedicated server the base logic is left exactly as the author wrote it.
- Must load **after** NPC Bases, which in turn needs Bandits. `mod.info` already declares it.
- Credit where it is due: NPC Bases is by Shaint and the Bandits NPC engine is by Slayer. Neither is mine, and neither declares a license - which is exactly why nothing of theirs is copied into this mod.

<a name="mods"></a>

<h3><img src=".github/img/t-suite.en.svg" alt="More mods for two" width="100%"></h3>

**Mods ask for “the player”. Player 1 always answers.** Split-screen is the mode that carries the most bugs in stable B42, and the mods worth playing with are built for singleplayer or online. On a gamepad it is worse: the new aiming will not even let you shoot a zombie on the ground. The LX mods close that gap. Each one stands alone: install only what you need.

<p align="center">
<a href="https://github.com/litoxperaloca/LX_SplitAim"><img src=".github/img/m-split-aim.jpg" alt="Split Aim. Hit the one crawling at your feet again." width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_BanditsSplit"><img src=".github/img/m-bandits-split.jpg" alt="Bandits Split. Bandits finally know there are two of you." width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_Extraction_mode_Splitscreen_gamepad"><img src=".github/img/m-extraction.jpg" alt="Extraction Mode. Two go in. Two come out." width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_TaxiDriver"><img src=".github/img/m-taxi-driver.jpg" alt="Taxi Driver. Call a cab in the middle of the apocalypse." width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_JUAN_DE_LOS_MUERTOS"><img src=".github/img/m-juan-de-los-muertos.jpg" alt="Juan de los Muertos. We kill your loved ones. How may I help you?" width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_ALifeSplit"><img src=".github/img/m-a-life-split.jpg" alt="A-Life Split. NPCs see both of you. And act on it." width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_CoopFixes"><img src=".github/img/m-coop-fixes.jpg" alt="Co-op Fixes. The one to install first." width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_HeliPackSplit"><img src=".github/img/m-heli-pack.jpg" alt="Heli Pack Split. Player 2 gets to fly too." width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_SPLITSCREEN_JOYRIDE"><img src=".github/img/m-joyride.jpg" alt="Joyride Split. One drives. The other shoots from the roof." width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_SPLITSCREEN_GAMEPAD_CompanionCommand"><img src=".github/img/m-companion-command.jpg" alt="Companion Command. A squad for each of you." width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_SPLITSCREEN_CONTEXTMENU_BUILDING"><img src=".github/img/m-quick-build.jpg" alt="Quick Build. Build without opening the giant window." width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_SPLITSCREEN_WELCOME_PACKAGE"><img src=".github/img/m-starter-kit.jpg" alt="Starter Kit. Shotgun, machete and backpack from minute one." width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_SPLITSCREEN_SKILLS_IMPROVE"><img src=".github/img/m-skills-boost.jpg" alt="Skills Boost. Start fighting, not grinding." width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_NextGenNPCSplit"><img src=".github/img/m-nextgen-npc.jpg" alt="NextGen NPC Split. Amy cooks for both of you." width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_SPLITSCREEN_GAMEPAD_Living_NPC"><img src=".github/img/m-living-npc.jpg" alt="Living NPC Split. Two families. One screen." width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_SPLITSCREEN_GAMEPAD_ReviveFriend"><img src=".github/img/m-revive-friend.jpg" alt="Revive Friend Split. One button to get your friend back up." width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_SPLITSCREEN_GAMEPAD_YoTeLlevo"><img src=".github/img/m-yo-te-llevo.jpg" alt="Yo Te Llevo Split. Leg wound? Get on my shoulder." width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_SPLITSCREEN_GAMEPAD_LAST_HOSPITAL"><img src=".github/img/m-last-hospital.jpg" alt="Last Hospital Split. One story, told to both of you." width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_SPLITSCREEN_GAMEPAD_Stay-With-Me"><img src=".github/img/m-stay-with-me.jpg" alt="Stay With Me Split. She stays with both of you." width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_SPLITSCREEN_GAMEPAD_GirlfriendMod"><img src=".github/img/m-girlfriend.jpg" alt="Girlfriend Mod Split. One partner each. Nobody shares." width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_TheodoreSplit"><img src=".github/img/m-theodore.jpg" alt="Theodore Split. Your son finally sees both of you." width="15%"></a>
<img src=".github/img/m-npc-bases-aca.jpg" alt="NPC Bases Split. The map keeps filling up as you travel." width="15%">
<a href="https://github.com/litoxperaloca/LX_HydeCoSplit"><img src=".github/img/m-underground.jpg" alt="Knox Underground Split. Go down together. One mask each." width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_SPLITSCREEN_TEXTURE_OPTIMIZER"><img src=".github/img/m-texture-optimizer.jpg" alt="Texture Optimizer. A car shows up and the screen doesn’t freeze." width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_GunworksSplit"><img src=".github/img/m-gunworks.jpg" alt="Gunworks Split. The grenade lands where you aim." width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_LifestyleSplit"><img src=".github/img/m-lifestyle.jpg" alt="Lifestyle Split. Dance together. The world already ended." width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_RasBodySplit"><img src=".github/img/m-ras-body.jpg" alt="ra’s Body Split. Player 2 comes back just as you left them." width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_SPLITSCREEN_GAMEPAD_BanditsVehiclesExp"><img src=".github/img/m-bandits-vehicles.jpg" alt="Bandits Vehicles Split. They come by car. And now for both of you." width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_BetterPerformanceOnLowPCs"><img src=".github/img/m-low-pc.jpg" alt="Better Performance. Don’t let the body pile slow you down." width="15%"></a>
<a href="https://github.com/litoxperaloca/LX_SPLITSCREEN_PERFORMANCE"><img src=".github/img/m-split-performance.jpg" alt="Split-Screen Performance. The game paints everything twice. This mod spreads it out." width="15%"></a>
</p>

<details>
<summary><b>What each one does</b></summary>

- [LX Split Aim](https://github.com/litoxperaloca/LX_SplitAim). Hit the one crawling at your feet again.
- [LX Bandits Split-Screen Fix](https://github.com/litoxperaloca/LX_BanditsSplit). Bandits finally know there are two of you.
- [LX Extraction Mode Split-Screen + Gamepad](https://github.com/litoxperaloca/LX_Extraction_mode_Splitscreen_gamepad). Two go in. Two come out.
- [LX Taxi Driver](https://github.com/litoxperaloca/LX_TaxiDriver). Call a cab in the middle of the apocalypse.
- [LX Juan de los Muertos](https://github.com/litoxperaloca/LX_JUAN_DE_LOS_MUERTOS). We kill your loved ones. How may I help you?
- [LX A-Life Split-Screen Fix](https://github.com/litoxperaloca/LX_ALifeSplit). NPCs see both of you. And act on it.
- [LX Coop Fixes](https://github.com/litoxperaloca/LX_CoopFixes). The one to install first.
- [LX Heli Pack Split-Screen Fix](https://github.com/litoxperaloca/LX_HeliPackSplit). Player 2 gets to fly too.
- [LX Joyride Split-Screen + Gamepad](https://github.com/litoxperaloca/LX_SPLITSCREEN_JOYRIDE). One drives. The other shoots from the roof.
- [LX Companion Command Split-Screen + Gamepad](https://github.com/litoxperaloca/LX_SPLITSCREEN_GAMEPAD_CompanionCommand). A squad for each of you.
- [LX Split-Screen Quick Build](https://github.com/litoxperaloca/LX_SPLITSCREEN_CONTEXTMENU_BUILDING). Build without opening the giant window.
- [LX Split-Screen Welcome Package](https://github.com/litoxperaloca/LX_SPLITSCREEN_WELCOME_PACKAGE). Shotgun, machete and backpack from minute one.
- [LX Split-Screen Skills Boost](https://github.com/litoxperaloca/LX_SPLITSCREEN_SKILLS_IMPROVE). Start fighting, not grinding.
- [LX NextGen NPC Split-Screen + Gamepad](https://github.com/litoxperaloca/LX_NextGenNPCSplit). Amy cooks for both of you.
- [LX Living NPC Split-Screen + Gamepad](https://github.com/litoxperaloca/LX_SPLITSCREEN_GAMEPAD_Living_NPC). Two families. One screen.
- [LX Revive Friend Split-Screen + Gamepad](https://github.com/litoxperaloca/LX_SPLITSCREEN_GAMEPAD_ReviveFriend). One button to get your friend back up.
- [LX Yo Te Llevo Split-Screen + Gamepad](https://github.com/litoxperaloca/LX_SPLITSCREEN_GAMEPAD_YoTeLlevo). Leg wound? Get on my shoulder.
- [LX Last Hospital Split-Screen + Gamepad](https://github.com/litoxperaloca/LX_SPLITSCREEN_GAMEPAD_LAST_HOSPITAL). One story, told to both of you.
- [LX Stay With Me Split-Screen + Gamepad](https://github.com/litoxperaloca/LX_SPLITSCREEN_GAMEPAD_Stay-With-Me). She stays with both of you.
- [LX Girlfriend Mod Split-Screen + Gamepad](https://github.com/litoxperaloca/LX_SPLITSCREEN_GAMEPAD_GirlfriendMod). One partner each. Nobody shares.
- [LX Theodore Split-Screen Fix](https://github.com/litoxperaloca/LX_TheodoreSplit). Your son finally sees both of you.
- [LX HydeCo Underground Split-Screen Fix](https://github.com/litoxperaloca/LX_HydeCoSplit). Go down together. One mask each.
- [LX Split-Screen Texture Optimizer](https://github.com/litoxperaloca/LX_SPLITSCREEN_TEXTURE_OPTIMIZER). A car shows up and the screen doesn’t freeze.
- [LX Gunworks Split-Screen + Gamepad](https://github.com/litoxperaloca/LX_GunworksSplit). The grenade lands where you aim.
- [LX Lifestyle Split-Screen + Gamepad](https://github.com/litoxperaloca/LX_LifestyleSplit). Dance together. The world already ended.
- [LX ra's Body Mod Split-Screen Fix](https://github.com/litoxperaloca/LX_RasBodySplit). Player 2 comes back just as you left them.
- [LX Bandits Vehicles Split-Screen + Gamepad](https://github.com/litoxperaloca/LX_SPLITSCREEN_GAMEPAD_BanditsVehiclesExp). They come by car. And now for both of you.
- [LX Better Performance on Low PCs](https://github.com/litoxperaloca/LX_BetterPerformanceOnLowPCs). Don’t let the body pile slow you down.
- [LX Split-Screen Performance](https://github.com/litoxperaloca/LX_SPLITSCREEN_PERFORMANCE). The game paints everything twice. This mod spreads it out.

</details>

Found a bug? [Tell me here](https://github.com/litoxperaloca/LX_NPCBasesSplit/issues) and attach the end of your `console.txt` file.

If these mods made your co-op run work, you can buy me a coffee.

<a href="https://ko-fi.com/T2O829VMQJ"><img src=".github/img/b-cafe.en.svg" alt="Buy me a coffee"></a>

### License

**CC0 1.0 Universal**, public domain. Do whatever you want with it: copy it, change it, put it in a modpack, publish it, sell it. No permission needed, no credit required (though it is always welcome). See [`LICENSE`](LICENSE).

<p align="center"><sub>Mods made by <a href="https://github.com/litoxperaloca">litoxperaloca</a>, not affiliated with The Indie Stone. Project Zomboid is theirs, and each original mod belongs to its author.</sub></p>
