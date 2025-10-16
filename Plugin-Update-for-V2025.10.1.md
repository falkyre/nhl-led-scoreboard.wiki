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

