# Country Commands

Commands for founding and running a country. Base command: `/country` (alias `/c`).

Back to [[Commands]]. Managing a single region is covered on [[Region Commands]].

Unless noted otherwise, these commands act on **your own** country and need the listed rank permission. By default, every country rank permission belongs to the `leader` rank only.

## Founding and deleting

### `/country create <name>`
Founds a new country with your settlement as the capital.
- You must be the mayor of your settlement.
- Your settlement must be inside a region, and neither the settlement nor the region may already belong to a country.
- The founding cost (80,000 by default) is paid from your **personal** balance.
- You become the country's leader. Requires confirmation.

### `/country delete`
Deletes your country. Rank permission: `country.delete`. Requires confirmation, and the deletion is announced to the whole server.

## Information

| Command | What it does |
|---|---|
| `/country info [country]` | Shows a country's info screen. Without a name, it shows yours. |
| `/country list [criterion] [asc\|desc] [page]` | Lists all countries, 10 per page. |
| `/country citizenlist [country]` (alias `citizens`) | Lists a country's citizens. |
| `/country settlementlist [country]` (alias `settlements`) | Lists a country's settlements. |
| `/country regionlist [country]` (alias `regions`) | Lists a country's regions. |
| `/country bankhistory [page]` | Shows the country's transactions, 5 per page. Needs `country.bankhistory`. |

Sort criteria for `list`: `population` (default), `regions`, `settlements`, `balance`, `founded`, `name`.

## Claiming regions

### `/country claim`
Starts claiming the region you're standing in. Rank permission: `country.claim`.
- The region must border one of your regions. A region that doesn't border yours can still be claimed if both your country and the region are coastal.
- The claim cost is paid from the country bank and grows with the distance to your country.
- The claim isn't instant: it takes some time to finish, and the confirmation dialog shows how long. The start is announced to the whole server.
- Only a limited number of claims can run at the same time.
- Requires confirmation.

### `/country unclaim`
Acts on the region you're standing in. Rank permission: `country.unclaim`.
- If your country is **currently claiming** the region, the claim is cancelled.
- If your country **owns** the region, it is released. All of your country's settlements in that region leave the country, and their citizens lose their country ranks. You can't release your last region or the region of your capital. Requires confirmation.

## Settlements in the country

Settlements join with `/settlement joincountry`, see [[Settlement Commands]].

### `/country release <settlement>`
Removes a settlement from your country. Rank permission: `country.releasesettlement`. The capital, and a settlement whose citizens include the leader, can't be released. The settlement's citizens lose their country ranks. Requires confirmation.

## Money and taxes

| Command | What it does | Rank permission |
|---|---|---|
| `/country deposit <amount>` | Moves money from your balance into the country bank. | none, any citizen |
| `/country withdraw <amount>` | Moves money from the country bank to your balance. | `country.withdraw` |
| `/country set taxes <percentage>` | Sets the automatic tax that settlements pay to the country. | `country.settaxes` |

- A deposit that brings a bankrupt country back above the threshold (10,000 by default) ends the bankruptcy.
- `set taxes` accepts either a percentage (`15` = 15%) or a fraction (`0.15` = 15%). Any value of 1 or less counts as a fraction, so `1` means 100%. Values outside the server's allowed range are clamped.
- Taxes are automatically taken from any deposit into the bank of a country settlement (e.g. with a tax of 10%, any deposit into any settlement bank will automatically transfer 10% of the value to the country bank).

## Country settings

| Command | What it does | Rank permission |
|---|---|---|
| `/country set name <new_name>` | Renames the country. | `country.setname` |
| `/country set board <message>` | Sets the country board. Use `EMPTY` to clear it. | `country.setboard` |
| `/country set tag <tag\|none>` | Sets the country tag. `none` removes it. | `country.settag` |
| `/country set color <#hexcolor>` | Sets the map color. | `country.setcolor` |
| `/country set spawn` | Sets the country spawn to your position. | `country.setspawn` |
| `/country set icon <url\|none>` | Sets the map icon from an image URL. `none` removes it. | `country.seticon` |
| `/country set iconlocation` | Moves the map icon to your position. | `country.seticon` |

- `spawn` and `iconlocation` only work inside one of your country's regions.
- `icon` needs a map plugin on the server. The image is downloaded and first placed at the country spawn. `iconlocation` only works once an icon is set.

## Ranks

### `/country rank add <player> <rank>`
### `/country rank remove <player> <rank>`

Gives a country rank to, or takes one from, a citizen of your country. Default ranks: `leader`, `assistant`, `general`, `diplomat`, `treasurer`.

- Any rank other than leader needs `country.manage.ranks.other`.
- Giving someone the `leader` rank needs `country.manage.ranks.leader` and **hands over** leadership: the current leader loses the rank. Requires confirmation.
- The leader rank can't be removed directly. Give it to someone else instead.

## Titles

Unique titles (for example a kingdom or empire title) can be claimed by a country that owns the right regions. The titles are set up in `titles.yml`, and each title can be held by only one country at a time.

| Command | What it does | Rank permission |
|---|---|---|
| `/country title info <title>` | Shows a title's description and the effects it gives while equipped. | none |
| `/country title check <title>` | Shows which required regions you own (green) and which you're missing (red). | none |
| `/country title claim <title>` | Claims the title once all primary regions and enough secondary regions are owned. | `country.title.claim` |
| `/country title equip <title>` | Equips a title your country has claimed. | `country.title.equip` |
| `/country title unequip` | Unequips the current title. | `country.title.unequip` |

A successful claim is announced to the whole server.
