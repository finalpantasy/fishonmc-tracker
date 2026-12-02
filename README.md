# FishOnMC Tracker

![FishOnMC Tracker compendium showing the search and filter controls, the species list, and Bluegill selected at Cypress Lake](docs/screenshots/fish-compendium.png)

A local companion for the FishOnMC Minecraft server: browse the fish compendium, locations, bait and setup references, personal catch history, and completion objectives.

## Run locally

The app runs on Windows and requires Node.js 20 or newer.

1. Copy fishonmc-tracker.config.example.json to fishonmc-tracker.config.json.
2. Set the example instance value to your FishOnMC Minecraft instance.
3. Run Open-FishOnMC-Tracker.cmd.

No release binary is listed in this repository snapshot; the repository includes the local launcher and example configuration. The app binds to 127.0.0.1. Checklists and catch history stay in your browser. The optional Catch Collector writes structured catches inside the selected Minecraft instance; Tracker only reads them.

## Compendium and catch tracking

The bundled reference snapshot has 17 locations and 361 fish. Newly released Nile River fields that are not confirmed are marked Unverified. The interface links to the FishOnMC Wiki sources.

The optional [FishOn Catch Collector](https://github.com/finalpantasy/fishon-catch-collector) requires Minecraft 1.21.11, Fabric Loader, Fabric API, FishOnMC Extras, and Java 21. Its bundled README lists the exact compatible versions.

This is an unofficial community project, not affiliated with or endorsed by FishOnMC, Mojang, or Microsoft. The public repository excludes the private progression guide, research archive, local configuration, runtime logs, and player data. See [PRIVACY.md](PRIVACY.md).

## License and attribution

Tracker and Catch Collector source code is MIT licensed. Original replacement artwork is licensed separately under CC BY-NC-SA 4.0. FishOnMC Wiki-derived facts and media retain the Wiki's CC BY-SA 4.0 terms. See [RIGHTS.md](RIGHTS.md) for attribution and bundled-project notices.
