<p align="center">
  <a href="https://youtu.be/p4xjskbpdSk">
    <img src="https://i.ytimg.com/vi/p4xjskbpdSk/maxresdefault.jpg" alt="Watch the Black Box preview on YouTube" width="640"><br>
    ▶ Watch/See/Misunderstand
  </a>
</p>

# Black Box

**Mother/Amplifier/Void of all balance testing and fleet design tools/objects/constructs.**

*< Builder/modder/designer? Lucky you.*<br>
*You have been cleared to conduct/undergo/partake. >* ◼️

You want to find out how your faction/weapon/ship/fleet fares against the vanilla/any roster?<br>
You're trying to balance a particularly nasty boss fleet?<br>
You've spent three days arguing with yourself over whether a destroyer needs another five vents?<br>
You've put together a fleet in your campaign save and you'd like to turn it into a unique encounter for your mod?<br>
You just want to drown yourself in an absolutely unreasonable amount of the highest quality, most repeatable combat data?

**Good news. So did I. And then, I met the Object/Construct.**

Black Box lets you pit your campaign fleet against *any* bounty or a vanilla fleet you can choose from a *gigantic list* and leave both sides to Starsector's Admiral AI.<br>
Once/Fifty/Five Hundred/*Unknown* times.

After every completed fight, Black Box exports an **[expanded and enhanced Detailed Combat Results (DCR) report](#what-black-box-adds-to-dcr)**.

For instance, Black Box shows you exactly how much damage each weapon dealt to fighter shields, armor and hull. More on that later.

On top of the [in-game Intel reports](#review-the-results-in-game), Black Box automatically exports an **[HTML report](#html-reports-and-raw-data)** at the end of every batch. I wanted a summary modders would actually enjoy reading between refits.

[![Open the full Black Box report for five wins against Maximum Ordo. The first cost 139 DP and the fourth cost 38 DP.](.github/Black-Box-Report.png)](https://after-aero.github.io/Black-Box/ "Open the full HTML report")

Want the other fleet/enemy/Partner’s ships? Take his fleet into the campaign, refit it and export the lot, officers included, so you can craft your own boss battles/encounters/surprises.<br>
*< Unknowers copy their variants like non-transient/fixed entities. Pathetic/funny. >*

**My job is to give you *extremely high-quality* data. What you do with it is strictly between you, your design philosophy and the Object/Trial/Container.**

Black Box lets you do **<ins>a lot</ins>** of things.

*< You must keep reading/endure. Turning back is not permitted/possible. >*

## What you need

Black Box runs on **Starsector 0.98.5a RC10** and requires **MagicLib**, **Detailed Combat Results (DCR)**, **PatchLib** and **LazyLib**.

Put Black Box and its dependencies in `mods/` and enable all five in the launcher.

**LunaLib** is optional. Under **Black Box**, you can enable **Deploy All** for ordinary campaign battles.

## Pick a fleet

> **Ctrl + B** opens Black Box on the campaign map. It's the only shortcut you need.<br>
> **Ctrl + A** is optional. It toggles [Admiral AI for ordinary campaign battles](#watch-an-ordinary-battle) and has no effect on Black Box simulations.

Close any open menus first. Black Box takes priority over other mods using **Ctrl + B** on the map and during simulations. Ordinary battles keep their controls.

Each fight starts with fresh copies of both fleets. Ships keep their fits, officers, damage and base combat readiness (CR). Both sides fight fully crewed, so campaign crew shortages have no effect. Losses stay in the simulation. You don't accept a contract, earn a bounty or get to keep the wrecks.

1. Pick a fleet. Try **Remnant, Threat and Dwellers... → Remnant → Ordo**. If you're feeling particularly confident, there's an option for ten.
2. Check the lineup, then choose **Use as opponent...** to compare ship counts and deployment points (DP) on both sides. **Esc** takes you back to the same fleet.
3. Choose **Start 10 AI battles** to run your first batch at the default 2× speed. You can set the batch size anywhere from 1 to 500. The AI handles deployment, orders and piloting. The next fight starts three seconds after the last report lands.
4. When the batch ends, close the picker and open **E → Black Box**. Select the batch and scroll through **Report**. If you ran a single fight, open its individual report instead.

Press **Ctrl + B** during a fight to stop the batch and discard that fight. **Stop here** between fights keeps the last result. The first completed fight creates the report folder. Each result goes straight to disk.

### Review the results in game

**Report** shows what each win cost you, which ships survived and which weapons did the most damage. The bars show how much of your deployed DP you lost in each fight.

Under **Ships** and **Weapons**, click a column to sort or hover over a row for details. The [TSV exports](#html-reports-and-raw-data) go further.

**Fights** lists every run, newest first. Click a row marked **DCR** to open the full report.

Intel keeps your last five batches across campaigns and the last 20 individual reports until you load a save. Only batches set to two or more AI fights enter the batch history. If you stop early, only completed fights count.

Every completed fight stays on disk, including single fights and manual battles. Simulations stay out of DCR's **Combat** history and **L** statistics.

## Compare two refits

Open **E → Black Box**, select a batch, click **Compare** and pick the other batch. Black Box flags differences in battle settings, including **Deploy All** on either side. You can switch tabs without losing your comparison.

Run at least two AI fights per refit. Pick the same opponent from **[Saved fleets](#saved-fleets)** for both batches. Rolling the same faction at the same DP can give you different ships.

The first fight uses the fleet you previewed. **Fixed for batch** keeps it for every fight. **Regenerate each battle** rolls a new opponent from the second fight onwards. A hand-built fleet may come out exactly the same. Your side stays fixed either way.

Under **Objectives**, choose **Random layout**, **Off** or a fixed layout. Hover to preview it. Use the same fixed layout in both batches to keep the capture points in place. Terrain can still vary.

To compare outside the game, open both [`Report.html` files](#html-reports-and-raw-data) side by side in your browser.

### Deployment and speed

**Player Deploy All** tells your admiral to send in reinforcements as deployment points free up. The usual DP limit still applies.

**Speed** uses Starsector's native simulation multipliers. At 30×, the game runs 30 full combat steps per frame without sacrificing AI fidelity.

The simulation can only run as fast as your CPU allows. Check **Effective speed** in `Data/runs.tsv` to see the actual speedup. You can switch windows while the batch runs, provided your computer stays awake.

## Choose either side

**Use as my side** puts the previewed fleet on your side for simulations. Pick an opponent next. You can pit two bounties against each other this way. Combined fleets keep their separate commanders. Close Black Box or choose **Use my campaign fleet** to switch back.

Want to fly it yourself? **Fight it myself** gives you one battle with normal controls, even if you have the campaign Admiral AI switched on. You choose what to deploy, give orders and fly your flagship. Your batch settings stay put. You get the same reports, marked **Manual** in Intel and `Data/batch.tsv`.

### Generate a faction fleet

Choose **Ctrl + B → Generate faction fleet...**, search by faction name or ID and set a DP target. Black Box keeps the closest of up to three rolls. Check the actual DP before you pick a side. **Roll again** keeps your settings.

Starsector handles the loadouts and officers. You can change ship quality, request the faction's usual officer limit or turn off fleet-wide skills. S-mod counts are target averages. Remnants get a choice of AI cores instead of ship quality and officers.

Want 240 DP of Tri-Tachyon against 240 DP of Hegemony? Generate Tri-Tachyon, choose **Use as my side**, then generate the Hegemony fleet. Your DP target and compatible settings carry over until you close Black Box. Both lineups stay fixed for the whole batch.

### A word about bounties

Depending on your mod list, you may also see **Modded encounters...** under **Ctrl + B**. That’s where you’ll find unique fleets from other mods.<br>
*< If they are supported/understood/worthy. >*

**MagicBounties** lists the jobs loaded by MagicLib. Search by mod, name, faction or ID. Some jobs need a target that already exists in your save.

Some mods assign officers or refit ships when you accept a bounty. Black Box reproduces those changes for supported jobs. If it skips an unfamiliar script, the preview flags the fleet as **Opponent only**. To use the finished fleet on your side, accept the job in a test save and open Black Box while the target is out of combat.

## Replace and restore your campaign fleet

**Replace my campaign fleet...** lets you refit and export the ships. **Use a test save.** Confirming **Replace my fleet and skills** changes your ships, officers, level, XP and skills. You take the lead admiral's build. If the fleet has no admiral, your skills are cleared. An AI core keeps its ship, so you may find yourself in a command shuttle.

The first swap backs up your original fleet and character build. Further swaps keep that first backup. **E → Black Box → Original fleet in custody** shows what's stored and how to get it back, even after reloading.

**Ctrl + B → Restore original fleet and skills** discards the test fleet, including any new ships, officers and refits. Save or export anything you want to keep first. Credits and story points spent stay spent. Quest progress carries over. Restore before disabling Black Box.

## Save, import or export a fleet

Black Box saves and exports your **campaign fleet** even if you've picked another for simulations. Mothballed ships and command shuttles stay behind.

Choose **Ctrl + B → Save or export fleet**. Enter a name for your save or export.

- **Save fleet in Black Box** adds your lineup to **Ctrl + B → Saved fleets** across campaigns.
- **Export variants only** gives you a `.variant` file for each ship and each of its modules.
- **Export fleet + officers** gives you the variants and `Source/officers.json` with captain assignments, your officers' skills and your own. You're the admiral even if you're sitting in a shuttle.
- **Diable export** (enable in **LunaLib → Black Box**) *< For the author/pencil/slave. >*

### Saved fleets

A player/tester/liability tells you your boss fleet is impossible to beat. Ask them for their fleet.

**To share a fleet**, send its `.data` file from `mods/Black Box Files/Saved Fleets/`. Keep `Fleet Index.json` where it is.

**To import fleets**, drop their `.data` files in `mods/Black Box Files/Imported Fleets/`. Open **Ctrl + B → Saved fleets**. They appear automatically with the **[Imported]** tag.

Select the imported fleet and choose **Use as my side**. Pick your boss fleet as the opponent.

Leave the files there. Your fleet and theirs can have the same filename. If two imports share a name, choose **Keep Both** when copying them.

Save your fleet, refit it and save it again. If you reuse the name, you keep both versions. Under **Saved fleets**, pick the first version and choose **Use as my side**. Pick the second and choose **Use as opponent...**. Now you can settle the five vents argument without leaving the game.

Each battle starts with the loadouts, captains, AI cores, damage and base CR you saved. To refit an old lineup, choose **Replace my campaign fleet...** on a test save. You'll need the mods that supply the ships, equipment and skills.

To delete a version, open it in **Saved fleets** and choose **Delete saved fleet...**. Check the filename before you confirm. This permanently deletes that version across all campaigns.

### Exporting files for a mod

Open **`mods/Black Box Files/Files for Modders/`**. Each export gets its own folder with the date, fleet name and export type. The `.variant`, `.json` and `.csv` files are ready to use.<br>
*< The Friend/Handler/Overseer provides. >*

If Black Box can't start the export there, it uses `saves/common/Black Box/Exports/`.

## HTML reports and raw data

Open **`mods/Black Box Files/Battle Reports/`**. Each folder tells you when you ran the test and which fleets fought.

**Start with `Report.html`.** Open it in your browser to see what each win cost, which ship classes took the most losses and how the weapons on both sides performed. It works offline. You can send the file on its own.

After each fight, Black Box saves a DCR report and updates the totals in `Data/batch.tsv`. When the batch ends or you stop it with **Ctrl + B**, Black Box finishes the tables and writes the summary for all completed fights. Once `Report.html` appears, the whole folder is ready to share.

If Black Box can't write the first file there, the whole batch goes to `saves/common/Black Box/Reports/`. You'll see the path after the fight and in the batch report under **E → Black Box**.

For the numbers behind the summary, open **`Data/`**. If your spreadsheet asks for a delimiter, pick **Tab**.

| File | What to look for |
| --- | --- |
| `batch.tsv` | One row per side. Settings, win rate, DP lost, damage, disables and how much fight times and losses varied. |
| `runs.tsv` | Results, objectives and actual speed for each fight. Both sides show the outcome from your perspective. **DCR file** points to the full report from the batch folder. |
| `fleets.tsv` | The ships, loadouts, officers and skills each side brought to each fight. |
| `ships.tsv` | How long each ship was on the field, what it did and whether it came home. |
| `weapons.tsv` | Damage, kills and interceptions by side, ship class and weapon across the batch. |

Use **Hull ID** to tell ships with the same class name apart. Filter **Run** to isolate one fight. A destroyer that spent half the fight in reserve had half the time to shoot. Check **Deployed seconds** before condemning the poor thing.

Large tables continue in numbered parts, each with its own header. If a DCR report splits, read `003_part001.tsv`, `003_part002.tsv` and so on in order.

* **DP lost** counts disabled and destroyed ships. A 10 DP frigate deployed for two minutes costs 20 DP-minutes. **Ship damage per deployed DP-minute** divides damage to enemy shields, armor and hull by the fleet's total DP-minutes. Ships with zero DP or no recorded time sit this one out.
* **Fighter damage** adds shields, armor and hull. You also get each separately, plus kills.
* **Confirmed EMP through shields %** tells you what share of tracked ship EMP went through shields. **Unknown EMP contact %** tells you how much the tracker couldn't classify. Neither measures the odds of piercing a shield.
* **Win %** comes with a 95% Wilson interval. A wide interval means the result is still imprecise. It assumes independent fights under the same conditions.

## What Black Box adds to DCR

**Black Box also comes with a DCR add-on built for batch testing. You get the extra stats in ordinary campaign battles too.**<br>
*< Surprise/elation/despair. >*

**In game**, the combat summary separates damage to ships from damage to fighters for both fleets. The weapon table puts **Ship dmg** and **Fighter dmg** alongside the kill counts. Both damage columns include shields, armor and hull.

For Black Box fights, open `DCR/` in the [batch folder](#html-reports-and-raw-data). Fight 3 is `003.tsv`. Exporting it again from Intel writes to the same place. Ordinary campaign exports stay in `saves/common/DetailedCombatResults/`.

In **Damage**, filter **Target Ship** to **Fighters**. Each row totals the damage one ship dealt with one weapon to enemy fighters and fighter-sized drones. Shields, armor and hull have separate columns.

EMP weapons get some much-needed attention. You can see how much EMP each one put through shields and how often it knocked out enemy weapons and engines.

**EMP damage by target** shows how much EMP each weapon dealt to each target. For weapon and engine disables, **EMP only** means the hit dealt no physical damage. **Mixed** means it did. **Through shield** marks a piercing arc. An **Exposed** hit can still land on armor.

In rare instances of generosity/force-feeding, your battle report can include extra data for mechanics unique to select mods.<br>
*< Author/again/predictable… >*

## Watch an ordinary battle

Press **Ctrl + A** on the campaign map to hand future battles to the Admiral AI. Press it again to take command back for the next fight. The AI starts switched off. Each save remembers your choice. The **Ctrl + B** menu warns you when it's on. These are real campaign battles. Anything you lose stays lost.

Ctrl + A leaves Black Box fights and the refit simulator alone.

## License

Copyright © 2026 After/Aero. All rights reserved.

Black Box is free for personal, non-commercial use. You can publish your own fleet designs and test results, and share links to this repo, its [releases](https://github.com/After-Aero/Black-Box/releases) and the official downloads.

Making a submod or a compatibility patch? Go ahead. You can publish it and list Black Box as a required or optional dependency for your own non-commercial mod. Ship your own files and point players to the [official download](https://github.com/After-Aero/Black-Box/releases/latest).

Black Box is a mod for modders. It isn't publicly advertised and is only distributed through this repository. Making it a hard dependency for a publicly released mod might be ill-advised. Optional integration is probably the way to go.

If you’d like to share the files themselves, edit its files or use its code in another project, please get my written permission first. See the [full license](LICENSE).

## The first and only rule of Black Box
Don't mention the Object/Trial/Container in public.<br>
*< Creative allusions are permitted/tolerated/expected. >*

**I would tell you to mind who you [share this](https://github.com/After-Aero/Black-Box) with, but you've demonstrated sufficiently good judgement by getting this far.**

*< The preceding statement/lie is part of the selection/elimination process. >*
