<h1>Config.yml</h1>
<p>The config.yml file is used to configure the ModObserver plugin. Below is a sample configuration file with explanations for each section.</p>
<pre>
```yaml
mode: "whitelist" # Options: "whitelist" or "blacklist"
# This determines whether the server will allow only specified mods (whitelist) or block specified mods (blacklist).

fabric-api-autodetect: false
# This setting allows the plugin to automatically detect Fabric API mods.
# If set to true, it will automatically include Fabric API mods in the list of whitelisted/blacklisted mods.
# Fabric api is anything named "fabric-[something]-v[number]" and these modids: "mixinextras", "fabric-api", "fabricloader", "fabric-api-base", "minecraft", "java", "fabric-renderer-indigo".

use-hashes: false
# This setting determines whether to use SHA-256 hashes for mod verification.
# If set to true, the plugin will use hashes to verify mods alongside their modids
# You can get the hash of a specific file from the Config Generator or on this website: https://hash-file.online/

check-nested-mods: false
# This setting allows the plugin to check nested mods within mod files.
# Nested mods are mostly embeded apis and libraries

allow-command-interface: true
# This setting allows admins to use the command interface
# If set to false, the command interface will be disabled.

modobserver-kick-message: "<red>Your mods don’t match the server’s requirements. Please review them and try again.</red>"
# This message is displayed to players when they are kicked from the server due to mod mismatches.

modobserver-required-message: "<red><bold>ModObserver is missing!</bold></red>\nThis server uses ModObserver to check and manage mods. You’ll need to install it before you can join.\n\nDownload it here:\n<gold>curseforge.com/minecraft/mc-mods/mod-observer</gold>\n<dark_green>modrinth.com/mod/mod-observer</dark_green>"
# This message is displayed to players who do not have the mod installed.

ignored-players:
    - "Sn0wix_"
    - "Admin"
# Players listed here will be ignored by the plugin and do not need to have the mod installed.
````
</pre>



# Config.yml

The `config.yml` file is used to configure the ModObserver plugin. Below is a sample configuration file with explanations for each section.

```yaml
mode: "whitelist" # Options: "whitelist" or "blacklist"
# This determines whether the server will allow only specified mods (whitelist) or block specified mods (blacklist).

fabric-api-autodetect: false
# This setting allows the plugin to automatically detect Fabric API mods.
# If set to true, it will automatically include Fabric API mods in the list of whitelisted/blacklisted mods.
# Fabric api is anything named "fabric-[something]-v[number]" and these modids: "mixinextras", "fabric-api", "fabricloader", "fabric-api-base", "minecraft", "java", "fabric-renderer-indigo".

use-hashes: false
# This setting determines whether to use SHA-256 hashes for mod verification.
# If set to true, the plugin will use hashes to verify mods alongside their modids
# You can get the hash of a specific file from the Config Generator or on this website: https://hash-file.online/

check-nested-mods: false
# This setting allows the plugin to check nested mods within mod files.
# Nested mods are mostly embeded apis and libraries

allow-command-interface: true
# This setting allows admins to use the command interface
# If set to false, the command interface will be disabled.

modobserver-kick-message: "<red>Your mods don’t match the server’s requirements. Please review them and try again.</red>"
# This message is displayed to players when they are kicked from the server due to mod mismatches.

modobserver-required-message: "<red><bold>ModObserver is missing!</bold></red>\nThis server uses ModObserver to check and manage mods. You’ll need to install it before you can join.\n\nDownload it here:\n<gold>curseforge.com/minecraft/mc-mods/mod-observer</gold>\n<dark_green>modrinth.com/mod/mod-observer</dark_green>"
# This message is displayed to players who do not have the mod installed.

ignored-players:
    - "Sn0wix_"
    - "Admin"
# Players listed here will be ignored by the plugin and do not need to have the mod installed.
```