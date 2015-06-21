#Folder structure
Structure of Unity Assets folder   

 - Animations  
 - Animators  
 - Audio  
 - Fonts  
 - Materials  
 - Prefabs
    - Gameplay
    - UI
 - Scenes
    - Levels: scenes with gameplay
    - UI  
 - Scripts
    - Components: scripts to be added as components of game objects
    - Editors: scripts to be added to the editor
 - Sprites

#Scene structure  
 - Main camera
 - Game play: game objects with script components
    - Actors: game objects player can control
    - Items: game objects player cannot control
 - Environment: game objects without script components
 - UI: Main menu, ...
 - Management: empty game objects with script components to manage the game (save game volume, respawn player, ...)

#Naming convention
1. Pascal case, eg: ComplicatedVerySpecificObject
2. Do not use *final*, *v1*, *in progress*
3. Most specific description on the left. *PauseButton* instead of *ButtonPause*
4. If names follow a sequence (like different ground tiles), use number: *GroundTile0*, *GroundTile1*. **Start with 0**
5. Naming backups:
  1. Copy game object *Player*
  2. Name the new game object *__Player_backup*
  3. Make changes to game object *Player*
  4. If things go fine, delete *__Player_backup*
