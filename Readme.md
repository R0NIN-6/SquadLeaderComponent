
# Squad Leader Component (Unreal Engine 5.7 C++ Plugin)
![Shooter Pawns](/Images/PluginThumbDesigner.png)
## Description
A lightweight component for turning your character into a squad leader of AI pawns. The player can control the AI squad members to follow, hold, or move to a new location. Utilizes Behavior Trees written entirely in C++ for easy extension. Suitable for 1st person or 3rd person-style games.  

> Note: This README focuses on installation and basic setup. Adapt the usage to match your project’s character architecture.

## Requirements
- Unreal Engine 5.7
- Enhanced Input
- Optional: Visual Studio 2022 with the “Game development with C++” workload (Windows) for expanding the codebase

## Installation

1. Close the Unreal Editor.
2. Create a `Plugins` folder in your project root if it doesn’t already exist:
	- `<YourProject>/Plugins/`
3. Copy the plugin folder into your project:
	- `<YourProject>/Plugins/SquadLeaderComponent/`
4. Right-click your `.uproject` and select **Generate Visual Studio project files**.
5. Open the generated `.sln` and build the project (Development Editor / Win64).
6. Launch the project. If prompted to rebuild modules, choose **Yes**.
7. In Unreal Editor, go to **Edit → Plugins**, find the plugin, and enable it if needed.
8. Restart the editor when prompted.


## Verify it’s working
- Open Unreal Editor → **Edit → Plugins** and confirm the *Squad Leader Component* plugin is listed and enabled. Also ensure Enhanced Input is enabled
![Plugin setup](/Images/Plugin.png)
![Enhanced Input](/Images/Plugin2.png)

- In the **Add Component** menu for your Default Pawn Blueprint, confirm the Squad Leader component (Default display name is *SLCPlayer*) entry appears and add it.
![Component Setup 1](/Images/Component1.png)

- Confirm the Squad properties are now available, use the provided Input Data Asset and then set 'AISquad Member Class' to the blueprint of your choice (the class should have animation/movement already setup):
![Component Setup 2](/Images/Component2.png)

- Start the game and 3 of blueprints will spawn behind the player:
![In game](/Images/Game1.png)

## Basic Controls
- Move to Location: The team moves to the target location and halts on arrival.
- Toggle Hold/Follow: The squad always starts in follow state but can be ordered to hold





