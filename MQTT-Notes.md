Possible topics:

scoreboard/live/goal
payload will be {"away": True, "team": away_name, "preferred_team": pref_team_only,"score": self.away_score}
or {"home": True, "team": home_name, "preferred_team": pref_team_only,"score": self.home_score}
scoreboard/live/penalty
payload will be {"home": True, "team": home_name}
or {"away": True, "team": away_name}
scoreboard/live/status
status will have a payload {"period": period, "clock": clock,"score": score}
scoreboard/state
States will have payload of a string: off_day, game_day, pregame,postgame, intermission

The MQTT will also listen for PUBLISH messages at the server to control the scoreboard:

Possible messages that will arrive
scoreboard/control/showboard/
showboard payload will be a string that is the boardname
scoreboard/control/brightness/<level, 1-100>
scoreboard/control/screensaver/on
scoreboard/control/screensaver/off
screensaver payload will either be on/off string
scoreboard/control/test/goal
scoreboard/control/test/penalty
scoreboard/control/test/queue
test payload will be strings goal, penalty or queue

## Sample config settings

This section of the config.json would need to be added under the sbio section
```
{  
   "enabled": true,
   "broker": "192.168.100.3",
   "port": 1883,
   "auth": {
	    "username": "",
	     "password": ""
           },
   "main_topic": "scoreboard"
}
```


