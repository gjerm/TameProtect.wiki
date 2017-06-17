Here is the default configuration for the plugin.

    damage_while_riding: true
    mount_on_command: true
    command_timeout: 5
    message_prefix: ""
    messages:
      ride: "&cYou are not allowed to ride this animal!"
      harm: "&cYou are not allowed to harm this animal!"
      permission: "&cYou do not have permission to perform this command!"
      unknown: "&7&oThis player is unknown."
      offline: "&7&oThis player is offline."
      add: "&7&o&p was added as a member of this &w."
      remove: "&7&o&p was removed as a member of this &w."
      owner: "&7&oThe owner of this &w was changed to &p."
      configuration: "&7&oThe configuration was reloaded successfully."

Let's walk through the configuration options.

**damage_while_riding**   
If this is true, horses and other rideable animals will take environmental damage (for example fall damage and lava) when a player is riding it. If it is false, the animal will always be protected from environmental damage.


**mount_on_command**  
If this is true, the player will mount a rideable animal even when having performed a command. If false, players will be kicked off the animal if they performed a command.

**command_timeout**  
This specifies how long, in seconds, the player has from performing a command to right click the animal to perform it.

**message_prefix**  
If specified, this will add any text you want to the messages that the plugin sends.

## Messages

The messages themselves are fairly straight forward. You are able to use normal colour codes in the text, but there are two additional special parameters.

**&p** will insert the name of the relevant player. For example, if you added a person to a protection, this will be the name of the person you added.  
**&w** will insert the name of the relevant animal.
