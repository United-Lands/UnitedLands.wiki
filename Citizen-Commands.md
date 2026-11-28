# Citizen Commands

Commands about you as a player: your profile, your money and your account. Base command: `/citizen` (alias `/cit`).

Back to [[Commands]].

## Profile and information

### `/citizen info [player]`
Shows a citizen's profile. Without a name, it shows your own.

### `/citizen playtime [player]`
Shows a citizen's total playtime, including the current session, and their activity score. Without a name, it shows your own.

### `/citizen list [criterion] [asc|desc] [page]`
Lists all citizens, 10 per page. Click a name to open that citizen's profile.

| Criterion | Sorts by | Default direction |
|---|---|---|
| `balance` (default) | Personal balance | Descending |
| `joined` | Date first joined | Ascending |
| `name` | Name, shows their settlement | Ascending |

The arguments can be given in any order, e.g. `/citizen list joined desc 2`.

### `/citizen bankhistory [page]`
Shows your personal transactions, 5 per page, newest first: deposits, payments, plot purchases and so on.

## Money

### `/balance [player]` (alias `/bal`)
Shows your balance, or another player's.

### `/pay <player> <amount>` (also `/paymoney`)
Sends money from your balance to another citizen. The amount must be positive and you need enough money. The recipient is notified if they are online.

## Web

### `/ulweb login <code>`
Confirms a login on the UnitedLands web interface. The website shows you a code; enter it here to link the session to your Minecraft account. Codes expire after a short time.
