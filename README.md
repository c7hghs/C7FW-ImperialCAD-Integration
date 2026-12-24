<p align="center">
  <img src="docs/banner.webp" alt="C7FW + ImperialCAD. Beta release" width="100%">
</p>

<p align="center">
  <a href="https://docs.c7scripts.co.uk/paid/c7fw/dependencies/c7fw-+-imperialcad-installation">Documentation</a> ·
  <a href="../../releases/latest">Download</a> ·
  <a href="https://discord.gg/P2xavUdWcn">Discord</a> ·
  <a href="https://store.c7scripts.co.uk/scripts/c7fw">C7 Framework V3</a>
</p>

# C7 Framework + ImperialCAD

Links [C7 Framework V3](https://store.c7scripts.co.uk/scripts/c7fw) characters to ImperialCAD, so players don't have to make them twice.

This is a beta. If something goes wrong, tell us in our [Discord](https://discord.gg/P2xavUdWcn).

## What it does

| In the framework | In ImperialCAD |
|---|---|
| You create a character | The same character is created |
| You pick a character to play | It becomes your active civilian |
| You leave that character | Your active civilian is cleared |
| You delete a character | That character is deleted |

### What it sends

| Detail | What ImperialCAD gets |
|---|---|
| Name, date of birth, gender, ethnicity, height, weight | The character's own |
| Driver's license | Valid |
| Hair, eyes, address, phone number | Unknown |

## What you need

| Needed | Notes |
|---|---|
| C7 Framework V3 | The folder must be called `c7-scripts-framework-v3` |
| ImperialCAD resource | Set up and working, and called `ImperialCAD` |
| ImperialCAD subscription | Advanced or higher |
| oxmysql | You already have this if you use the framework |
| Discord | Players need Discord linked to FiveM, or their character can't be sent |

## Install

1. Download `C7FW-ImperialCAD-Integration.zip` from [Releases](../../releases/latest).
2. Unzip it and put `C7FW-ImperialCAD-Integration` in your resources folder.
3. Check your `server.cfg` sets `imperial_community_id` and `imperialAPI`. They are ImperialCAD's own settings, so follow its setup guide. Keep your API key private.
4. Add this to your `server.cfg`, after oxmysql, ImperialCAD and the framework:

```
ensure C7FW-ImperialCAD-Integration
```

5. Restart your server.

It makes its own database table, `c7_fw_imperialcad`. There's nothing to import.

## Check it works

Look in the server console when it starts. Lines that begin with `[C7FW ➔ ImperialCAD]` say if ImperialCAD, oxmysql and the framework were found, and if a setting is missing.

Characters made before you installed this aren't linked.

## For developers

Two server events tell your own scripts what happened:

| Event | When | Data |
|---|---|---|
| `c7fw:ImperialCAD:CharacterCreated` | ImperialCAD made the character | `src`, then `char_id`, `imperial_ssn` and `response` in a table |
| `c7fw:ImperialCAD:CharacterRemoved` | ImperialCAD deleted the character | The same. `imperial_ssn` is empty if the character was never linked |

## License

Copyright (C) 2026 C7 Scripts. This integration is free software under the [GNU General Public License v3.0](LICENSE), and comes with no warranty. C7 Framework V3 and ImperialCAD are separate products with their own terms.

C7 Scripts isn't connected to ImperialCAD.
