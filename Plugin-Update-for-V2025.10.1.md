# Plugin Update

This PR updates the nhl-led-scoreboard project to use a metadata-driven plugin system and introduces a new utility for managing cache files and addressing root permission issues. These changes aim to improve plugin management, dependency handling, and simplify fixing permission problems that can arise when running the scoreboard with sudo.

## Key Features:

* Metadata-driven plugin system with plugin.json configuration.
* Improved git clone logic for better handling of refs, branches, and tags.
* Plugin dependency validation and automatic installation.
* A new cache and permission cleanup utility.
* Version compatibility checking for plugins.

## Breaking Changes:

Plugins now require a plugin.json file.
Old plugins without metadata will not load.
Plugin authors need to add plugin.json to their repositories.

## Migration Required:

Users must run sudo ./scripts/sbtools/sb-cleanup-cache --delete-cache --fix-perms (or sudo ./scripts/sbtools/sb-cleanup-cache -d -f) after merging this PR to fix potential root-owned file issues that would prevent plugin updates.

# 🧩 Plugin Updates Required After Updating to 2025.10.1
After updating to this release, plugins must be updated following these steps:

# ⚡ TL;DR / BLUF:
1. Edit your plugins.json if you have plugins installed:
 `nano plugins.json → replace "ref": "latest" with "ref": "main"`
2. Run `./scripts/sbtools/sb-cleanup-cache -f -d` twice and make sure the report is clean
3. Backup your customized plugin files such as `config.json` or `custom_holidays.csv`
4. Update your plugins with python plugins sync

## 🔧 Step 1: Update plugins.json
If it exists, edit your plugins.json file in the main scoreboard folder and change each plugin’s ref from latest to main.

Example:
```
{
  "plugins": [
    {
      "name": "holiday_countdown_board",
      "url": "https://github.com/kas21/nls-plugin-holiday-countdown-board.git",
      "ref": "main"
    },
    {
      "name": "nfl_board",
      "url": "https://github.com/kas21/nls-plugin-nfl-board.git",
      "ref": "main"
    }
  ]
}
```
>[!NOTE]
>📝 This is a one-time change required if you had plugins installed from the last release.

## 🧹 Step 2: Clean Up Old Files
Run the cleanup script to remove cached and root-owned files that can prevent plugin updates:

`./scripts/sbtools/sb-cleanup-cache -f -d`
Run it twice to ensure everything is fully cleaned.
Your second run should look like this:
```
✓ No __pycache__ directories found.
✓ /tmp/sb_cache does not exist
✓ No root-owned files found (excluding cache files)
```
>[!WARNING]
>⚠️ Until the next release, this cleanup script must be run each time before updating plugins.
>A fix is planned to remove the need for this step in the future.

## 🗂️ Step 3: Backup Your Changes
Make sure you have a copy of your config.json or any other custom files like custom_holidays.csv.
This plugin system is still in beta/testing and may not restore custom files correctly during this update.
This issue should be resolved in a future release.

## 🔄 Step 4: Update Plugins
Once plugins.json is updated and cleanup is complete, run:

`python plugins.py sync`
This will download and install the latest plugin versions.

✅ Done!
After this one-time setup, future updates will just require:

1. Running the cleanup script
1. Running python plugins sync

