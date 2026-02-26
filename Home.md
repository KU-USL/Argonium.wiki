Welcome to the Argonium wiki!

# What is Argonium?
Argonium is a sample project for [VizUTM](https://github.com/KU-USL/VizUTM) based on the Argon UTM backend. The application itself is meant for Air Traffic Controllers (ATCs) and UAS Service Suppliers (USS). It allows them to visualize and observe a digital twin of their airspace. They can freely roam around and select the digital twins to learn more information.  
<img alt="UTMDigitalTwinsUI" src="https://github.com/user-attachments/assets/1e304146-1aff-40b2-bc61-939db3331825" />

## Where to Start
### Explorers
If you just want to try the application yourself, check out the guide on [[using Argonium|Using Argonium]].

### Developers
Clone the repo and check out the project from Unity Editor. Play the project in the editor to explore. (Documentation and Wiki coming soon). 

## Features
- **Free Roam:** Fly around to any location in the world (Feature from Cesium)
- **Cache Mode:** Visualize UTM digital twins without a deployed backend (Default, data limited to Chicago)
- **Live Mode:** Connect to an Argon backend for live airspace visualization
- **Cesium OSM:** Visualize basic 3D structures in areas without Google 3D Tile coverage (Feature from Cesium)
- **UTM Digital Twins:** Visualize Geofences, Flight Declarations, and RID. (Cache Mode has no RID data or simulation)
- **Info Panel:** Hover and select an item to learn more information about it.

