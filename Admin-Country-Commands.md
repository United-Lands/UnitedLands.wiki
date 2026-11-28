# Admin Country Commands

Base command: `/ula country` (alias `/ula c`). Requires `united.lands.admin`.

Back to [[Commands]]. The player versions are on [[Country Commands]].

Admin commands take the country's name as an argument and skip the usual rank, cost and confirmation checks.

## Creating and deleting

| Command | What it does |
|---|---|
| `/ula country create <country_name> <capital>` | Creates a country with no leader and `<capital>` as its capital. The settlement must be in a region, and neither the settlement nor the region may belong to a country. |
| `/ula country delete <country>` | Deletes a country. |

## Regions

| Command | What it does |
|---|---|
| `/ula country claim <country> <region> [claim_seconds]` | Starts a claim on an unowned region for a country. There's no cost and no adjacency check. `claim_seconds` sets how long the claim takes; leave it out to finish the claim immediately. |
| `/ula country unclaim <region>` | Takes a region from its country. All settlements in that region leave the country, and their citizens lose their country ranks. |

To move a region straight to a country without a claim, see [[Admin Region Commands]].

## Settlements

| Command | What it does |
|---|---|
| `/ula country settlement add <country> <settlement>` | Adds a settlement to a country. The settlement must be in a region the country owns and not already be in a country. |
| `/ula country settlement remove <country> <settlement>` | Removes a settlement from a country. |
| `/ula country set capital <country> <settlement>` | Changes the capital. |

## Bank

| Command | What it does |
|---|---|
| `/ula country deposit <country> <amount>` | Adds money to the country bank. |
| `/ula country withdraw <country> <amount>` | Removes money from the country bank. |

## Ranks

| Command | What it does |
|---|---|
| `/ula country rank add <country> <player> <rank>` | Gives a citizen of the country a country rank. |
| `/ula country rank remove <country> <player> <rank>` | Removes a country rank. |

Unlike the player command, giving out `leader` here doesn't take the rank from the current leader.

## Settings

| Command | What it does |
|---|---|
| `/ula country set name <country> <new_name>` | Renames a country. |
| `/ula country set tag <country> <tag\|none>` | Sets or removes the tag. |
| `/ula country set color <country> <#hexcolor>` | Sets the map color. |
| `/ula country set spawn <country>` | Sets the country spawn to your position. |
| `/ula country set icon <country> <url\|none>` | Sets or removes the map icon. |
| `/ula country set iconlocation <country>` | Moves the map icon to your position. |

## Attributes and modifiers

| Command | What it does |
|---|---|
| `/ula country attributes list <country> [--base]` | Lists a country's attributes. By default it shows the final values with modifiers applied; `--base` shows the values without modifiers. |
| `/ula country modifiers list <country>` | Lists a country's modifiers. |
| `/ula country modifiers add <country> <attr_key> <mod_key> <mode> <value_mod> <max_value_mod> <min_value_mod> <daily_change_mod>` | Adds a modifier. `mode` is `ADD` or `MULTIPLY`. |
| `/ula country modifiers remove <country> <attr_key> <mod_key>` | Removes a modifier. |

Country attributes include `REGION_CLAIM_TIME` (seconds a region claim takes) and `MAX_PARELLEL_CLAIMS` (how many claims can run at once). The modifier arguments work the same way as for settlements, see [[Admin Settlement Commands]].
