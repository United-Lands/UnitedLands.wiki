# Region Commands

Regions are the large areas that countries claim. Base command: `/region` (alias `/r`).

Back to [[Commands]]. Claiming and giving up regions is done with [[Country Commands]].

## Information

### `/region info [region]`
Shows a region's info screen. Without a name, it shows the region you're standing in.

## Managing a region

The commands below act on **the region you are standing in**, and that region must belong to your country. You need the listed rank permission in your country. Exception: the region's **administrator** can use all of them in their own region, whatever their rank.

| Command | What it does | Rank permission |
|---|---|---|
| `/region set name <new_name>` | Renames the region. | `region.setname` |
| `/region set administrator <player>` | Makes a citizen of your country the region's administrator. | `region.setadministrator` |
| `/region set admintitle <title\|clear>` | Sets the administrator's title shown for this region, e.g. `Governor`. `clear` removes it. | `region.setadministrator` |
| `/region toggle <toggle> <on\|off>` | Sets a region-wide toggle. | `region.manage.toggle` |
| `/region permission <permission> <group> <on\|off>` | Sets who may do what on the unclaimed land of the region. | `region.manage.perms` |

- **Toggles:** `pvp`, `monsters`, `animals`, `fire`, `explosions`
- **Permissions:** `break`, `place`, `containers`, `switch`, `block_use`, `interact`
- **Groups:** `region_residents`, `country_residents`, `foreigners`
- Administrator titles can't contain formatting codes and have a maximum length (24 characters by default).

By default, all region rank permissions belong to the country `leader`.
