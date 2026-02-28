# CarrotCollector

Unity game - rabbit collects carrots

## TODO
- fix rabbit speed (too slow atm)
- check if carrots respawn or one time pickup??
- joystick - which one is best? fixed feels clunky
- win condition works? need to test properly
- add score maybe? or not...

## project structure

Assets/
- Scripts/Player.cs - movement, collision detection for carrots
- Scenes/Game.unity - main scene with everything
- Sprites/ - rabbit_small, carrot, grass images, you_win
- Joystick Pack/ - different joystick controllers (Fixed, Dynamic, Floating... idk what Variable does yet)

## controls

joystick on screen, move rabbit, collect carrots. simple

## notes

- using InputSystem (.inputactions file)
- joystick has like 4 versions, need to decide which one is best for the game
- base joystick class is in Assets/Joystick Pack/Scripts/Base/Joystick.cs
- editor scripts for configuring in inspector (pretty handy)

## what's left

- playtesting
- maybe add obstacles? (mentioned in initial plan but haven't done it yet)
- performance check on mobile
- animations for carrot pickup would be nice but not critical
- actually read through Player.cs code...




