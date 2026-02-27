# Obtaining the Application
Argonium was made with Unity 2022. Support for other versions is not guaranteed. 

Versions of the build can be obtained from the [releases](https://github.com/KU-USL/Argonium/releases). 

You can obtain a build with the latest commits or for a different platform by downloading the Unity Project. 
 
# Controls
Argonium supports both controller (Xbox and Xbox-based) as well as keyboard and mouse as input schemes. 
## Controller
The controller utilizes the crosshair in the center of the screen to determine what will be selected. It cannot interact with the UI in the main experience. Controller does not currently support an on-screen keyboard; Settings cannot be configured via the controller alone. 
<img alt="ControlScheme" src="https://github.com/user-attachments/assets/ed46b663-235d-4492-b2a2-3d4101ee3695" />

## Keyboard and Mouse
With keyboard and mouse, you can hover any object with the cursor and **Left-Click** to select. The crosshair can be ignored.

| Movement                    | Interaction                             |
|-----------------------------|-----------------------------------------|
| `WASD` – Move               | `Left-Click` – Select                   |
| `Q` – Fly Down              | `I` – Toggle Info Panel                 |
| `E` – Fly Up                | `R` – Toggle RID Hitbox                 |
| `Right-Click + Drag` – Look | `F` – Toggle Flight Declaration Hitbox |
|                             | `G` – Toggle Geofence Hitbox            |

# Using the Application

## Settings
### Mandatory Settings
These settings must be configured before running the application.
- **Enable Cache Mode:** Toggling this will allow using the experience without deploying a UTM backend. It will use saved responses from Argon and perform visualization with offline data.
     _OR_  
- If you have a compatible backend deployed, you can enter the details.
	- **Passport URL:** URL of the passport authentication server.
	- **Argon URL:** URL for the UTM backend server.
	- **Client ID CC:** ID token for the client credentials flow.
	- **Client Secret CC:** Secret token for the client credentials flow.

### Optional Settings
These are optional settings that can be toggled as needed. 
- **Enable Cylindrical Buffer:** A toggle that changes the flight declaration to use a cylindrical buffer with a fixed radius instead of the standard 4D buffer. It's primarily here to showcase that the DTs can be modified. 
- **Enable Cesium OSM:** We rely on Google Photorealistic 3D Tiles for the 3D map, but they have [limited coverage](https://developers.google.com/maps/coverage). Cesium OSM buildings serve as a substitute for urban buildings in areas with limited coverage. 

## Runtime
Once the application obtains an access token for Argon (or starts in cache mode), it automatically displays the UTM digital twins and keeps them up to date. The user can freely move and look around the Cesium globe to explore the virtual environment. Hovering over an object highlights it to show what will be selected; when selected, the object becomes darker, and its details appear in an information panel in the top-right, which can be toggled on or off. Because some objects can be inside others, users can switch selection modes to ignore certain object types and select those behind or inside them. The details shown in the information panel depend on the object type; coordinates for geofences and flight declarations are intentionally omitted for now due to limited UI space and the volume of data they would introduce.