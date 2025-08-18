Whitelist, blacklist and required mods list use json formatting. You can edit them manually or use the Config Generator.

See also: [config.yml](https://github.com/Sn0wix/Mod-Observer/wiki/config.yml)

# Config Generator
This tool, accesible through [Modmenu](https://modrinth.com/mod/modmenu), generates a config file containing all the loaded mods. You can adjust which parameters are used. The generated file is located in /config/mod_observer/{date}T{time}.json

# Json config syntax
## Modid and hash declaration
The json config files are used to store the mod lists. An entry contains the modid and optionaly the hash of the mod file, for example:
```json
{
  "mod1": "2258971d8dffb380eebbc5a4c5d79406c93c30dcc38948927f01ad40cf8fbd0e",
  "mod2": ""
}
```
If the hash is not present, it doesn't take it into account even when hash checking is enabled. 
If an entry in the generated config does not contain the hash, it means it can not be calculated by the client.
## Nested mods
Nested mods are stored in a list under the modid of the parent mod. For example, if you have a mod with the id `mod-with-nested-mods` and it has two nested mods with ids `nested-mod-1` and `nested-mod-2`, the config would look like this:
```json
{
  "mod-with-nested-mods": {
    "nested-mod-1": "",
    "nested-mod-2": ""
  }
}
```
When the hash is present, it is stored in the modid field sepparated by space like this:
```json
{
  "mod-with-nested-mods d1e022c6d06a6d550bf14ba1bc91c4958933e9845254f85b1339bedde5ccd25a": {
    "nested-mod-1": "",
    "nested-mod-2": ""
  }
}
```
Nested mods do not support hashes, so they are always empty.