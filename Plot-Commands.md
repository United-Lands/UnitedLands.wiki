# Plot Commands

A plot is a single claimed chunk of a settlement. Plot commands always act on **the chunk you are standing in**. Base command: `/settlementchunk` (alias `/plot`).

Back to [[Commands]]. See also [[Settlement Commands]].

## Information

### `/plot info`
Shows the plot's info screen: owner, type, price, trust and overrides.

## Buying and owning plots

### `/plot buy`
Buys the plot if it's for sale. The price goes from your balance to the settlement bank. You become the owner and the plot's trust list is cleared.
- Normally you have to be a citizen of the settlement. **Freehold** plots can be bought by anyone.
- Banished players can't buy plots in that settlement.

### `/plot abandon`
Gives up a plot you own. Its trust list is cleared.

### `/plot forsale <price|clear>` (alias `fs`)
Puts an unowned plot up for sale, or `clear` takes it off the market. Rank permission: `settlement.plot.sell`. A plot that already has an owner can't be put up for sale.

### `/plot evict`
Removes the plot's owner and clears its trust list. Rank permission: `settlement.plot.evict`. Only the mayor can evict the mayor.

## Plot types

### `/plot type <type>`
Changes the plot's type. Rank permission: `settlement.plot.settype`. Changing the type resets the plot's own permission and toggle overrides.

Plot types are set up in the config. Some need an extra rank permission, some are limited per settlement, and some cost money from the settlement bank. The default types:

| Type | Extra permission |
|---|---|
| `none` (normal plot) | – |
| `fortress` | – |
| `farm` | – |
| `wilds` | – |
| `freehold` | `settlement.plot.settype.freehold` |
| `inn` | `settlement.plot.settype.inn` |
| `bank` | `settlement.plot.settype.bank` |
| `arena` | `settlement.plot.settype.arena` |

## Plot owner settings

The **plot owner** can use the commands below on their own plot. Settlement members with the listed rank permission can use them on any plot of their settlement.

### `/plot permission <permission> <group> <on|off>`
Overrides the settlement's permissions for this plot. Rank permission: `settlement.plot.permissions`.
- **Permissions:** `break`, `place`, `containers`, `switch`, `block_use`, `interact`
- **Groups:** `settlement_residents`, `region_residents`, `country_residents`, `foreigners`

### `/plot toggle <toggle> <on|off|unset>`
Overrides the settlement's toggles for this plot. `unset` goes back to the settlement's setting. Rank permission: `settlement.plot.toggle`.
- **Toggles:** `pvp`, `monsters`, `animals`, `fire`, `explosions`

### `/plot trust add <player>`
### `/plot trust remove <player>`
### `/plot trust list`
Manages who is trusted on this plot. Rank permission for add/remove: `settlement.plot.trust`. Anyone can see the list.
