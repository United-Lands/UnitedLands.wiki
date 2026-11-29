# Commands

UnitedLands has a lot of commands, so they are split into player commands and admin commands, and then by what they act on.

## Player commands

| Page | Covers |
|---|---|
| [[Citizen Commands]] | Your own profile, playtime, bank history, money and web login |
| [[Settlement Commands]] | Founding and running a settlement, claims, ranks, trust, banishment |
| [[Plot Commands]] | Single claimed chunks ("plots"): buying, selling, plot types, plot trust |
| [[Region Commands]] | Managing a region that your country owns |
| [[Country Commands]] | Founding and running a country, region claims, ranks, titles |
| [[Chat Commands]] | Chat channels and custom channels |

## Admin commands

All admin commands are subcommands of `/uladmin` (alias `/ula`) and need the `united.lands.admin` permission.

| Page | Covers |
|---|---|
| [[Admin Settlement Commands]] | Managing any settlement and its plots |
| [[Admin Country Commands]] | Managing any country |
| [[Admin Region Commands]] | Assigning regions to countries |
| [[Admin Server Commands]] | Reloading, map rendering, region import, Towny import, forcing a new day |

There are no separate admin citizen commands. To add or remove a player from a settlement, or change their ranks, use the [[Admin Settlement Commands]] and [[Admin Country Commands]].

## Reading the syntax

- `<argument>`: required.
- `[argument]`: optional.
- `a|b`: pick one of the options.
- Names usually require spaces written as underscores, e.g. `New_Haven`, to be recognized as a single argument. Exceptions (like settlement boards) are marked.

## Things that apply to most commands

**Worlds.** Settlement, plot, region and country commands only work in the worlds listed under `general.worlds` in the config.

**Ranks, not server permissions.** Most settlement and country actions are allowed or blocked by your settlement or country *rank* (mayor, co-mayor, leader, ...). These rank permissions are set in `permissions.yml` and are **not** server permission nodes, so setting them in LuckPerms has no effect. Each command page lists the rank permission it needs and which ranks have it by default.

**Confirmations.** Commands that are hard to undo (creating, deleting, leaving, merging, claiming regions, handing over leadership, ...) open a confirmation dialog with **Approve** and **Cancel** buttons. Bedrock players get a form instead. Requests expire after a while (60 seconds by default). If anything relevant changes before you approve, for example you lost the rank or someone else claimed the land, the request is cancelled and you have to run the command again.

**Bankruptcy.** While a settlement or country is bankrupt, most of its management commands are blocked. Depositing money is still possible, and once the bank is back above the configured threshold, the bankruptcy ends.

**Bank plots.** If the server has `economy.require-bank-plot` turned on, settlement and country deposits and withdrawals only work while standing in a bank plot.
