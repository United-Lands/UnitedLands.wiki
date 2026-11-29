# Settlement Commands

Commands for founding and running a settlement. Base command: `/settlement` (alias `/s`).

Back to [[Commands]]. Commands for single claimed chunks are on [[Plot Commands]].

Unless noted otherwise, these commands act on **your own** settlement and need the rank permission in the *Rank permission* column. See [Default rank permissions](#default-rank-permissions) at the bottom of this page.

## Joining, leaving and founding

| Command | What it does | Rank permission |
|---|---|---|
| `/settlement create <name>` | Founds a new settlement at your position. | none |
| `/settlement invite <player>` | Invites an online player to your settlement. | `settlement.invite` |
| `/settlement leave` | Leaves your settlement. | none |
| `/settlement kick <player>` | Removes a citizen from your settlement. | `settlement.kick` |
| `/settlement delete` | Deletes your settlement. | `settlement.delete` |

**`create`**: You can't already be in a settlement, and the chunk you're standing in must be unclaimed. The founding cost (8,000 by default) is paid from your **personal** balance. You become the mayor, and the chunk becomes the settlement's home chunk and spawn. If the area belongs to a country's region, the confirmation dialog warns you about it. Requires confirmation.

**`invite`**: The invited player must be online and not in a settlement. They get a confirmation dialog and join when they approve it.

**`leave`**: The mayor and the country leader can't leave; hand the rank to someone else first. When you leave, you lose all settlement and country ranks and any region administrator roles, and plots you owned go back to the settlement. Requires confirmation. Also works while the settlement is bankrupt.

**`kick`**: You can't kick yourself, the mayor or the country leader. The kicked player loses their ranks and plot ownership in the same way as with `leave`.

**`delete`**: A country's capital can't be deleted. Requires confirmation, and the deletion is announced to the whole server.

## Information

| Command | What it does |
|---|---|
| `/settlement info [settlement]` | Shows a settlement's info screen. Without a name, it shows yours. |
| `/settlement list [criterion] [asc\|desc] [page]` | Lists all settlements, 10 per page. |
| `/settlement map` | Shows a map of the claims around you. Run it again to hide the map. |
| `/settlement bankhistory [page]` | Shows your settlement's transactions, 5 per page. Needs `settlement.bankhistory`. |

Sort criteria for `list`: `citizens` (default), `size`, `balance`, `upkeep`, `founded`, `name`.

## Spawn and travel

### `/settlement spawn [settlement]`
Without a name, it teleports you to your own settlement's spawn. With a name, it teleports you to that settlement's **visitor spawn**, which only works if the settlement is public (see `toggle public` below). You have to stand still for a few seconds; moving cancels the teleport.

### `/settlement fly`
Turns on flight. You need a flight permission on the server (`united.lands.flight` by default). Flight is limited to places you're allowed to fly in, such as your own settlement's land.

## Claiming land

| Command | What it does | Rank permission |
|---|---|---|
| `/settlement claim` | Claims the chunk you're standing in. | `settlement.claim` |
| `/settlement autoclaim <on\|off>` | Claims chunks automatically as you walk. | `settlement.claim` |
| `/settlement unclaim` | Gives up the chunk you're standing in. | `settlement.unclaim` |

- Claims are paid from the settlement bank. Unless the server allows it, settlements can't claim across the border of their home region. If they can, the other region needs to be either unowned or be part is the same country.
- To turn `autoclaim` on, you must be standing in one of your settlement's chunks. `autoclaim off` always works.
- You can't unclaim the home chunk or a chunk that holds the spawn or the visitor spawn.

## Money and taxes

| Command | What it does | Rank permission |
|---|---|---|
| `/settlement deposit <amount>` | Moves money from your balance into the settlement bank. | none, any citizen |
| `/settlement withdraw <amount>` | Moves money from the settlement bank to your balance. | `settlement.withdraw` |
| `/settlement set taxes <percentage>` | Sets the automatic income tax for citizens. | `settlement.settaxes` |

- A deposit that brings a bankrupt settlement back above the threshold (5,000 by default) ends the bankruptcy.
- `set taxes` accepts either a percentage (`15` = 15%) or a fraction (`0.15` = 15%). Any value of 1 or less counts as a fraction, so `1` means 100%. Values outside the server's allowed range are clamped to the nearest limit.
- Taxes are automatically taken from any trade-based player income (NPC trading ot chest-shop trading). For example, a tax of 10% means that whenever a player gets money from a successful trade order or chestshop action, 10% of it will be deducted and placed in the settlement bank instead.

## Settlement settings

| Command | What it does | Rank permission |
|---|---|---|
| `/settlement set name <new_name>` | Renames the settlement. | `settlement.setname` |
| `/settlement set board <message>` | Sets the settlement board. Use `EMPTY` to clear it. | `settlement.setboard` |
| `/settlement set tag <tag\|none>` | Sets the short tag shown in chat. `none` removes it. | `settlement.settag` |
| `/settlement set color <#hexcolor>` | Sets the map color, e.g. `#3A7BD5`. | `settlement.setcolor` |
| `/settlement set spawn` | Moves the citizen spawn to your position. | `settlement.setspawn` |
| `/settlement set visitorspawn` | Moves the visitor spawn to your position. | `settlement.setspawn` |

- Board and tag can't contain formatting codes, and both have maximum lengths (200 characters for the board and 8 visible characters for the tag, by default).
- Both spawns must be inside your settlement's claims.

## Toggles and permissions

### `/settlement toggle <toggle> <on|off|unset>`
Rank permission: `settlement.manage.toggle`.

| Toggle | Effect when on |
|---|---|
| `public` | Anyone can use `/settlement spawn <name>` to visit (only `on`/`off`) |
| `pvp` | Players can fight each other |
| `monsters` | Hostile mobs can spawn |
| `animals` | Passive mobs can spawn |
| `fire` | Fire can spread and burn blocks |
| `explosions` | Explosions damage blocks |

`unset` removes the settlement's own setting so that the default applies again.

### `/settlement permission <permission> <group> <on|off>`
Sets who may do what on the settlement's land. Rank permission: `settlement.manage.perms`.

- **Permissions:** `break`, `place`, `containers`, `switch`, `block_use`, `interact`
- **Groups:** `settlement_residents`, `region_residents`, `country_residents`, `foreigners`

Example: `/settlement permission containers country_residents on` lets every citizen of your country open chests in your settlement.

Individual plots can override these settings, see [[Plot Commands]].

## Trust and banishment

| Command | What it does | Rank permission |
|---|---|---|
| `/settlement trust add <player>` | Trusts a player on all of your settlement's land. | `settlement.addtrust` |
| `/settlement trust remove <player>` | Removes that trust. | `settlement.removetrust` |
| `/settlement trust list` | Lists trusted players. | none |
| `/settlement banish add <player>` | Banishes a player from your settlement. | `settlement.addbanish` |
| `/settlement banish remove <player>` | Lifts a banishment. | `settlement.removebanish` |
| `/settlement banish list` | Lists banished players. | none |

You can't banish yourself or a citizen of your settlement. Banished players can't buy plots in your settlement.

## Ranks

### `/settlement rank add <player> <rank>`
### `/settlement rank remove <player> <rank>`

Gives a rank to, or takes a rank from, a citizen of your settlement. Default ranks: `mayor`, `co-mayor`, `treasurer`, `landlord`, `banker`, `noble`.

- Giving out or removing any rank other than mayor needs `settlement.manage.ranks.other`.
- Giving someone the `mayor` rank needs `settlement.manage.ranks.mayor` and **hands over** the mayorship: the current mayor loses the rank. Requires confirmation.
- The mayor rank can't be removed directly. Give it to someone else instead.

## Country membership

### `/settlement joincountry`
Joins the country that owns your settlement's region. Rank permission: `settlement.joincountry`. Your settlement must not already be in a country, and the country must not be bankrupt. Requires confirmation.

To leave a country, the country has to release the settlement (`/country release`, see [[Country Commands]]). With UnitedWars active, the settlement can also revolt against the country to gain independence.

## Merging settlements

Two settlements can merge into one. The dissolving settlement's land and citizens move to the remaining settlement. Both commands need `settlement.merge`.

| Command | Your settlement... |
|---|---|
| `/settlement merge <other>` | ...remains, and `<other>` is merged into it. |
| `/settlement mergeinto <other>` | ...is dissolved into `<other>`. |

Rules:
- The mayor of the other settlement must be online; they get a confirmation dialog. With `mergeinto`, you first confirm yourself and then the other mayor confirms.
- The dissolving settlement can't be a capital.
- Both settlements must be in the same country (or both in no country).
- Both must be in the same or neighbouring regions, or both outside any region.

## Default rank permissions

These are the defaults from `permissions.yml`. Your server may have changed them.

| Rank permission | mayor | co-mayor | treasurer |
|---|:-:|:-:|:-:|
| `settlement.claim` | ✔ | ✔ | |
| `settlement.unclaim` | ✔ | | |
| `settlement.invite` | ✔ | ✔ | |
| `settlement.kick` | ✔ | | |
| `settlement.delete` | ✔ | | |
| `settlement.setname` | ✔ | | |
| `settlement.setboard` | ✔ | ✔ | |
| `settlement.setspawn` | ✔ | | |
| `settlement.setcolor` | ✔ | | |
| `settlement.settag` | ✔ | | |
| `settlement.settaxes` | ✔ | | ✔ |
| `settlement.withdraw` | ✔ | ✔ | ✔ |
| `settlement.bankhistory` | ✔ | ✔ | ✔ |
| `settlement.manage.perms` | ✔ | ✔ | |
| `settlement.manage.toggle` | ✔ | ✔ | |
| `settlement.manage.ranks.mayor` | ✔ | | |
| `settlement.manage.ranks.other` | ✔ | ✔ | |
| `settlement.addtrust` / `removetrust` | ✔ | | |
| `settlement.addbanish` / `removebanish` | ✔ | | |
| `settlement.joincountry` | ✔ | | |
| `settlement.merge` | ✔ | | |
| `settlement.plot.sell` / `evict` / `trust` / `permissions` / `toggle` | ✔ | ✔ | |
| `settlement.plot.settype` (+ freehold, inn, bank, arena) | ✔ | | |
