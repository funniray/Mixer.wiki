### Note: All permissions default to OP
  
# Commands  
```YAML
/ipause:
  Description: Pauses interactive buttons
  Permission: mixer.commands.pause
  Usage: None
/istop:
  Description: Stops interactive
  Permission: mixer.commands.stop
  Usage: None
/istart:
  Description: Starts interactive
  Permission: mixer.commands.start
  Usage: None
/iswitchscene:
  Description: Sets the default scene to the specified scene
  Permission: mixer.commands.switchscene
  Usage: /iswitchscene <scene>
/iresetscene:
  Description: Resets the specified scene
  Permission: mixer.commands.resetscene
  Usage: /iresetscene <scene>
/mixer:
  Description: Main command that does various things
  Permission: mixer.commands.mixer
  Usage: Depends, do /mixer in game
```

# Additional Permissions
```YAML
mixer.runcommands: Players with this permission will run interactive Commands when buttons are pressed.
mixer.receiveMessages: Lets the player recieve messages from the Mixer plugin.
```