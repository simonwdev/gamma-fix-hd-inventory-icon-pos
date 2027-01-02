# Fix HD Inventory Icon Position (GAMMA)

This mod corrects the inventory in S.T.A.L.K.E.R. GAMMA when you use HD icons.
It puts icons, scopes, silencers and marks in the correct position. It also
restores some inventory functions that the HD icon framework removes.

This mod does not add icons. It corrects how the game shows the icons from other
mods.

## Why this mod is necessary

An HD icon is two times as wide and two times as high as a normal icon. Each HD
icon has a scale value that tells the game to show it at half size. The mod
HD_Inventory_Icons_Framework ("the framework") adds this scale value to the game.

Two types of problem occur:

1. **Some mods ignore the scale value.** They use the full size of the HD icon in
   their calculations. Thus, they put items and marks in the wrong position.
2. **The framework contains old copies of files from other mods.** The game uses
   the old copies, so newer functions in those files do not operate. The game
   does not show an error.

Icon packs cause a third type of problem. Two examples are Kos' GAMMA Remastered
Icon Pack (GRIP) and MartinLore's Stalker 2 icons. A pack changes the icon of a
base gun, but it does not always change the variants of that gun, for example a
version with a scope. Then a variant uses a mixture of old and new values, and the
game shows the wrong icon.

## What this mod fixes

### Item positions

| Related mod | Problem | Result with this mod |
|-------------|---------|----------------------|
| 464- Inventory Open Lag Reducer | An HD item uses too many cells after a sort. | The item uses the correct number of cells. |
| 468- Inventory Antifreeze | Sort errors occur when you add items to a large inventory. | The errors do not occur. |
| 110- SortingPlus | Items go to the wrong rows when you take or put items during looting. | Items go to the correct rows. |
| Looting Takes Time REDUX | There are large gaps between the items on a body. | The gaps do not occur. |

### Wrong, empty or small icons

| Related mod | Problem | Result with this mod |
|-------------|---------|----------------------|
| Stalker 2 icons, GRIP | Some gun variants show a part of a different gun, or an empty cell. The RPK-74 is an example. | The variant shows the icon of its base gun, or its own icon from the pack. |
| Stalker 2 icons, GRIP | Some guns keep their GAMMA icon, but the game shows it at half size. The SV-98 Nimble and the Vintorez are examples. | The icon has the correct size. |
| Stalker 2 icons, GRIP | An artefact in an IAM, AAC or AAM container shows an empty cell. | The container icon shows. |

### Scopes and silencers on gun icons

| Related mod | Problem | Result with this mod |
|-------------|---------|----------------------|
| HD Attachment Icons For GAMMA | Some guns show the diagonal inventory icon of a scope. | The gun shows the straight scope icon. |
| HD Attachment Icons For GAMMA | Some scopes are too far forward. The ACOG and the SUSAT are examples. | The scope is in the position that GAMMA uses. |
| GAMMA and all icon packs | The 9mm silencer is in the wrong position on the MP9 and the MP5K after the "Silencer Affinity" upgrade. | The silencer aligns with the barrel. |
| Stalker 2 icons | All silencers are too low on the MP5K. | The silencer aligns with the barrel. |
| GRIP | Scopes are above the gun and do not touch it. | The scope touches the gun. |
| GRIP | Silencers and sights are in the wrong position on guns that GRIP does not change. This includes guns from other mods, for example Kmack's SR2 Veresk Remodel. | The silencer touches the muzzle, and the sight is on the rail. |

### Marks on icons

| Related mod | Problem | Result with this mod |
|-------------|---------|----------------------|
| 110- SortingPlus | The favorite and junk marks are not on the icon. | The mark is at the right edge of the icon. |
| The Collector | The magnifier and the checkmark are to the right of the icon. | The mark is in the top right corner of the icon. |
| Hideout Furniture Expansion | The snowflake on meat in the fridge is to the right of the icon. | The snowflake is in the top right corner of the icon. |

### Item information and stacks

The framework removes these functions. This mod restores them.

| Related mod | Problem | Result with this mod |
|-------------|---------|----------------------|
| ilrathCXV's Meat Spoiling Timer in Tooltips | The tooltip does not show when meat becomes rotten. | The tooltip shows the hours that remain. |
| ilrathCXV's Meat Spoiling Timer in Tooltips | The picker (the strip that shows each item in a stack) does not open for meat or patches. | The picker opens, and you can select the freshest item. |
| UI Rework G.A.M.M.A. Style - Sota | The food tooltip shows satiety in kcal. | The tooltip shows satiety as a percentage. |
| UI Rework G.A.M.M.A. Style - Sota | A stack does not always show its best item. | The item in the best condition is at the top. |
| UI Rework G.A.M.M.A. Style - Sota | The tooltip rounds carry weight. It shows 1.58 kg as 2 kg. | The tooltip shows one decimal place. |

## Install the mod

1. Download the zip file from the [releases page](https://github.com/simonwdev/gamma-fix-hd-inventory-icon-pos/releases).
2. Install the zip file in MO2.
3. Move the mod near the end of the mod list, where the priority numbers are high.
4. Make sure that its priority number is higher than the numbers of these mods:
   - 464- Inventory Open Lag Reducer
   - Looting Takes Time REDUX
   - GRIP, if you use it
5. Enable the mod.

If two mods have the same file, MO2 uses the file from the mod with the higher
priority number.

If you use GRIP, disable HD Attachment Icons For GAMMA. The two mods move the
same scopes and silencers.

If you use The Collector, give it a lower priority number than the framework. The
Collector contains an old file that removes a correction from the framework.

### Update the mod

If you have v0.10.1 or an earlier version, select **Replace** in MO2. Do not
select **Merge**. Merge keeps two old files that hide some of the GRIP icons.

## Known limits

- **You do not use GRIP or the Stalker 2 icons.** 36 gun variants show the icon of
  their base gun and not their own icon. The two icons are almost the same.
- **The Mossberg 590 with GRIP.** Mod 423 (Mossberg 590 Reanimation) replaces the
  GRIP icon but keeps the GRIP scale value. The icon is too small.
- **Some items that are not guns.** Ammunition in very bad condition and the Death
  Lamp in a lead box can show an empty cell with an icon pack.
- **New versions of GRIP.** The scope and silencer positions come from GRIP v1.7. A
  different version can need new values.
- **Modded exes.** The favorite sort order and the carry weight fix need the modded
  exes.

## More information

[docs/TECHNICAL.md](docs/TECHNICAL.md) gives the cause of each problem, the
function of each file, and the debug instructions. Read it if you maintain this
mod or a mod that it changes.

This mod has the license in [LICENSE](LICENSE).
