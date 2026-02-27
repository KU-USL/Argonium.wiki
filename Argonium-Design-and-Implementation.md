# Application Structure
Argonium consists of four Unity scenes:
1. [[Main Menu|Argonium Design and Implementation# Main Menu]]
2. [[Settings|Argonium Design and Implementation# Settings]]
3. [[Runtime|Argonium Design and Implementation# Runtime]]
4. [[Credits|Argonium Design and Implementation# Credits]]

Each of these scenes are discussed in detail.

# Main Menu
This scene is fundamentally a scene loader for the other scenes. The menu itself is defined in the Game Object `Canvas`. The buttons call functions from [[MainMenuManager]] in the `MainMenuManager` Game Object in the scene hierarchy. 

# Settings
This scene contains the settings to configure the experience. The UI is defined in the Game Object `Canvas`. The logic for the scene is handled by the script [[SettingsManager]] in the Game Object of the same name.

# Runtime
This scene is built with the basic foundation for [using VizUTM](https://github.com/KU-USL/VizUTM/wiki/Using-VizUTM). It then incorporates additional functionality. The `Canvas` Game Object consists of a back button to go back to the main menu, a crosshair (black dot, center of screen), an info panel (hidden by default) and buttons for various modes:
- **I**: Toggle Info Panel Visibility
- **R**: Toggle RID Hitbox
- **F**: Toggle Flight Declaration Hitbox
- **G**: Toggle Geofence Hitbox

The `GameManager` Game Object holds most of the scripts defining the behavior in this scene. The logic for these UI elements are handled by [[UIManager]]. The [[RayCastSystem]] is responsible for handling the interactions with the digital twins. It is also responsible for applying the [[ShaderHighlightSystem]] on the Digital Twins to apply visual effects for actions such as hovering or selection. There is a [[ShaderHighlightSystem]] in the `GameManager` object that provides a reference to the [[RayCastSystem]]. Finally, there is a custom [[GameManager]] script responsible for starting the scene according the settings configured. 

# Credits
A scene for the credits of the application, including licenses. 