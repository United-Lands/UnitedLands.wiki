# Admin Settlement Commands

Base command: `/ula settlement` (alias `/ula s`). Requires `united.lands.admin`.

Back to [[Commands]]. The player versions are on [[Settlement Commands]] and [[Plot Commands]].

Admin commands take the settlement's name as an argument and skip the usual rank, cost and confirmation checks.

## Creating, deleting and merging

| Command | What it does |
|---|---|
| `/ula settlement create <name>` | Creates a settlement with no mayor at your position. The chunk must be unclaimed. |
| `/ula settlement delete <settlement>` | Deletes a settlement. A capital can't be deleted. |
| `/ula settlement merge <prevailing> <dissolving>` | Merges `<dissolving>` into `<prevailing>`. The dissolving settlement can't be a capital. Region, country and online checks are skipped. |

## Claims

| Command | What it does |
|---|---|
| `/ula settlement claim <settlement>` | Claims the chunk you're standing in for a settlement, for free and without adjacency checks. |
| `/ula settlement unclaim` | Unclaims the chunk you're standing in, whichever settlement owns it. The home chunk and spawn chunks are protected. |

## Bank

| Command | What it does |
|---|---|
| `/ula settlement deposit <settlement> <amount>` | Adds money to the settlement bank. |
| `/ula settlement withdraw <settlement> <amount>` | Removes money from the settlement bank. |

## Citizens and ranks

| Command | What it does |
|---|---|
| `/ula settlement citizen add <settlement> <player>` | Adds a player to a settlement. |
| `/ula settlement citizen remove <settlement> <player>` | Removes a player from a settlement. |
| `/ula settlement rank add <settlement> <player> <rank>` | Gives a citizen a settlement rank. |
| `/ula settlement rank remove <settlement> <player> <rank>` | Removes a settlement rank from a citizen. |

## Settings

| Command | What it does |
|---|---|
| `/ula settlement set name <settlement> <new_name>` | Renames a settlement. |
| `/ula settlement set tag <settlement> <tag\|none>` | Sets or removes the tag. |
| `/ula settlement set spawn <settlement>` | Sets the citizen spawn to your position. |
| `/ula settlement set visitorspawn <settlement>` | Sets the visitor spawn to your position. |
| `/ula settlement toggle <settlement> <toggle> <on\|off\|unset>` | Sets `public`, `pvp`, `monsters`, `animals`, `fire` or `explosions`. `unset` goes back to the default; `public` only takes `on` or `off`. |
| `/ula settlement permission <settlement> <permission> <group> <on\|off>` | Sets a settlement permission. Same permissions and groups as the player command. |

## Trust and banishment

| Command | What it does |
|---|---|
| `/ula settlement trust add <settlement> <player>` | Trusts a player on the settlement. |
| `/ula settlement trust remove <settlement> <player>` | Removes trust. |
| `/ula settlement trust list <settlement>` | Lists trusted players. |
| `/ula settlement banish add <settlement> <player>` | Banishes a player. |
| `/ula settlement banish remove <settlement> <player>` | Lifts a banishment. |
| `/ula settlement banish list <settlement>` | Lists banished players. |

## Attributes and modifiers

Settlements have attributes, such as claim cost reduction, that change over time. Each attribute has a current value, a minimum, a maximum and a daily change. Modifiers adjust these values.

| Command | What it does |
|---|---|
| `/settlement attributes [settlement]` | Shows a table of a settlement's modified attributes. Requires `united.lands.admin`. |
| `/ula settlement attributes list <settlement>` | Lists a settlement's base attributes. |
| `/ula settlement modifiers list <settlement>` | Lists a settlement's modifiers. |
| `/ula settlement modifiers add <settlement> <attr_key> <mod_key> <mode> <value_mod> <max_value_mod> <min_value_mod> <daily_change_mod>` | Adds a modifier. |
| `/ula settlement modifiers remove <settlement> <attr_key> <mod_key>` | Removes a modifier. |

For `modifiers add`:
- `attr_key` is the attribute to modify.
- `mod_key` is a name you choose for the modifier, so it can be removed later.
- `mode` is `ADD` or `MULTIPLY` (upper case).
- The last four values are numbers applied to the value, maximum, minimum and daily change.

## Plots

Base command: `/ula settlementchunk` (aliases `/ula sc`, `/ula plot`). Acts on the chunk you're standing in.

| Command | What it does |
|---|---|
| `/ula settlementchunk permission <permission> <group> <on\|off>` | Sets a plot permission override. |
| `/ula settlementchunk toggle <toggle> <on\|off\|unset>` | Sets a plot toggle override: `pvp`, `monsters`, `animals`, `fire`, `explosions`. |
