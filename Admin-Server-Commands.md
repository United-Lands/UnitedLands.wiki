# Admin Server Commands

Plugin-wide admin commands. Base command: `/uladmin` (alias `/ula`). Requires `united.lands.admin`.

Back to [[Commands]].

### `/ula reload`
Reloads `config.yml`, `chat.yml`, `titles.yml`, `permissions.yml`, the message files, the map renderer's messages and the web service config.

### `/ula forcenewday`
Runs the new-day task right away: taxes, upkeep, attribute changes and everything else that normally happens once per day.

### `/ula maprender <layer>`
Queues the given layer for redrawing on the web map. Needs a supported map plugin.

| Layer | Redraws |
|---|---|
| `settlements` | All settlements |
| `regions` | All regions |
| `regionsdebug` | All regions in debug colors (each region's own color from the import file) |
| `countries` | All countries |
| `all` | Settlements, regions and countries |

### `/ula import <world> <filename>`
Creates or updates regions in `<world>` from an SVG file in `plugins/UnitedLands/import/`. Both arguments are required. Leave the `.svg` extension off the file name. Each shape in the file becomes a region named after its ID.
- Existing regions keep their data; only their shape and default name are updated.
- A `_COASTAL` or `_ISLAND` suffix in a shape ID marks the region as coastal or as an island.
- Progress and errors are written to the server console.

### `/ula towny import [town]`
Imports data from Towny. Only available if Towny is installed.
- **With a town name**, it imports just that town as a settlement, with its plots, residents, mayor, trust, permissions and metadata.
- **Without arguments**, it imports every town that has a spawn and then every nation. Each region is given to the nation of its oldest nation town, settlements are assigned to their countries and capitals, and finally the map is re-rendered.

Towns and nations that were already imported are skipped, so the command is safe to run again. Problems, such as plots whose owner couldn't be found, are logged to the console.

### `/staffchat [message]` (alias `/stc`)
Staff chat, see [[Chat Commands]].

### `/channel remove <channel>`
Admins can delete any custom channel, not only their own. Admins can also create any number of channels and use formatting in channel tags.
