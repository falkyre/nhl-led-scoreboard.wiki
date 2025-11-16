As of V2025.10.0, there is now a board plugin system available that will allow other developers to create boards that will be inserted into the rotation along with the boards that are part of the main scoreboard code.  You would add the boards in the main scoreboard config.json in the states sections.  This will have to be done by hand as this will has not been added to the `nhl_setup` app.

In the main config.json, you will have a section called **states**.  Here's a sample:

```
"states":{
		"off_day": [
			"clock",
			"weather",
			"wxforecast",
			"wxalert"
		],
		"scheduled": [
			"team_summary",
			"weather",
			"wxforecast",
			"wxalert"
		],
		"intermission": [
			"scoreticker",
			"team_summary",
			"stats_leaders"
		],
		"post_game": [
			"team_summary",
			"scoreticker",
			"clock"
		]
	},
```
You would add the name of the new board into one of those sections in order for it to display.

>[!NOTE]
>These boards will never take over the live game flow of the core NHL board.  So don't expect the NFL board to be able to swap between live games for the NHL and NFL.


# Getting Started

Install plugins using plugin.py (see [PLUGINS.md](https://github.com/falkyre/nhl-led-scoreboard/blob/main/PLUGINS.md))

Each plugin has its own config in its respective directory under src/boards/plugins/

Note: The holiday countdown board requires the holidays Python package to be installed (see [README.md](https://github.com/kas21/nls-plugin-holiday-countdown-board/blob/main/README.md) in holiday_plugin_board repo)


# Important Notes

📖 Read the full release [README.md](https://github.com/falkyre/nhl-led-scoreboard/blob/main/README.md) first - it contains critical information about the release

📄 Check out the [PLUGINS.md README](https://github.com/falkyre/nhl-led-scoreboard/blob/main/PLUGINS.md) for information on how to use the plugin system

📄 Each plugin has its own README containing detailed plugin documentation located in the src/boards/plugins/<board name> directory

🐛 These are brand new - expect some bugs and rough edges

🙏 Be patient as we work through early issues

📬 Report any problems to @kas21 so he can get them fixed


# Currently Available Boards

_As of November 2025_
* [Holidays Board](https://github.com/kas21/nls-plugin-holiday-countdown-board) [Readme](https://github.com/kas21/nls-plugin-holiday-countdown-board/blob/main/README.md) Board Name: **holiday_countdown_board**
* [NFL Board](https://github.com/kas21/nls-plugin-nfl-board) [Readme](https://github.com/kas21/nls-plugin-nfl-board/blob/main/README.md) Board name: **nfl_board**

* [Dad Jokes Board](https://github.com/cipriani14/nls-dad-joke-board) [Readme](https://github.com/cipriani14/nls-dad-joke-board/blob/main/README.md) Board name: **dad_jokes**
