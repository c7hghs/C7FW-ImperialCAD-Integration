# C7 Framework and ImperialCAD integration

Links [C7 Framework V3](https://store.c7scripts.co.uk/scripts/c7fw) characters to ImperialCAD, so players don't have to make them twice.

This is a beta. If something goes wrong, tell us in our [Discord](https://discord.gg/P2xavUdWcn).

## What it does

| In the framework | In ImperialCAD |
|---|---|
| You create a character | The same character is created |
| You delete a character | That character is deleted |
| You pick a character to play | It becomes your active civilian |
| You leave that character | Your active civilian is cleared |

It sends the character's name, date of birth, gender, ethnicity, height and weight. The driver's license is set to Valid. Hair, eyes, address and phone number are set to Unknown.

## What you need

- C7 Framework V3 (`c7-scripts-framework-v3`)
- The `ImperialCAD` resource, set up and working
- An Advanced ImperialCAD subscription or higher
- oxmysql
- Players with Discord linked to FiveM. Without it, their character can't be sent.

## Install

1. On this page, click Code, then Download ZIP, and unzip it.
2. Rename the folder to `C7FW-ImperialCAD-Integration` and put it in your resources folder.
3. Check your `server.cfg` sets `imperial_community_id` and `imperialAPI`. They are ImperialCAD's own settings, so follow its setup guide. Keep your API key private.
4. Add this to your `server.cfg`, after oxmysql, ImperialCAD and the framework:

```
ensure C7FW-ImperialCAD-Integration
```

5. Restart your server.

It makes its own database table, `c7_fw_imperialcad`. There is nothing to import.

## Check it works

Look in the server console when it starts. Lines that begin with `[C7FW ➔ ImperialCAD]` say if ImperialCAD, oxmysql and the framework were found, and if a setting is missing.

Characters made before you installed this aren't linked.

## Help

Read the [installation guide](https://docs.c7scripts.co.uk/paid/c7fw/dependencies/c7fw-+-imperialcad-installation), or ask in our [Discord](https://discord.gg/P2xavUdWcn).
