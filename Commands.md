You can use the /modobserver command to partialy configure the plugin. This can be disabled in the [config.yml](https://github.com/Sn0wix/Mod-Observer/wiki/config.yml) file.
Players need /op permissions to use the command.
See also: [config.yml](https://github.com/Sn0wix/Mod-Observer/wiki/config.yml)

# /modobserver
- ## help
  Diplayes the help message
- ## getMods {player}
  Displays the mods a specified player is using.
- ## getModsRaw {player}
  Displays the raw packet sent by a specified player
- ## config reload
  Reloads the config.yml file
- ## mode
    - ### show
      Shows the current mode
    - ### blacklist/whitelist
      Switches between blacklist and whitelist
- ## ignoredPlayers
    - ### add {player}
      Adds a player to ignoredPlayers list.
    - ### remove {player}
      Removes a player from the ignoredPlayers list.
    - ### show
      Prints the ignoredPlayers list.
    - ### clear
      Resets the ignoredPlayers list.