# Game Agent

### What it Does
The heart and soul of all NASB characters! This component acts as the central hub that all other components use to communicate and function.
### Notable Fields
- **Game Unique Identifier**: How the game will identify your character. This _must_ be unique to your character!
- **Spawn Agents**: Any agents your character is able to spawn go here (think projectiles).
- All fields following **Spawn Agents** are references to other components.

***

# Game Agent State Machine

### What it Does
This component is responsible for holding all the possible actions your character can partake, known in NASB as **State Actions**. Many **State Actions** are shared among characters, but each character will have their own moveset file that contains their unique abilities.
### Notable Fields
- **State Layers**: The moveset files that define the possible **State Actions** for your character.

***

# Game Agent Data

### What it Does
This component contains various pieces of data used by your character, including jump heights, roll distances, and any other data your character might need to keep track of.
### Notable Fields
- **Data Layers**: The ScriptableObjects that define the data for your character.

***

# Game Agent Controls

### What it Does
This component handles getting inputs from controller to character. You don't need to change anything on it, but your character needs to have it!

***

# Game Agent Standard Input

### What it Does
This component handles using the inputs from **Game Agent Controls** and using them to perform **State Actions**
### Notable Fields
- **Standard Input Trigger**: Handle translating inputs to **State Actions**. You shouldn't need to change these from the defaults.
- **Config**: Additional configuration.

***

# Game Agent Custom Calls

### What it Does
This component handles initializing and processing **Custom Calls** (generally used for actions too complex for the moveset format to handle on its own).
### Notable Fields
- **Custom Call Objects**: Holds references to all objects that contain a custom call (usually just a single object).

***

# Game Agent Jumps

### What it Does
This component handles your character's ability to jump.
### Notable Fields
- **Air Jumps**: The number of jumps your character can perform in the air.
- **Air Dashes**: The number of air dashes your character can perform before touching the ground.

***

# Game Agent Movement

### What it Does
This component handles movement and collisions (not hit/hurboxes) for your character.
### Notable Fields
- **Config**: Contains multiple tweakable values that determine how your character moves.
- **Moveconfig**: Contains additional settings for what your character is able to do.
- **Grab Edge State Id**: The ID for the State Action your character performs when grabbing the edge.
- **Size Bones**: The bones that will be used to create a bounding box used for collisions.

***

# Game Agent CPU

### What it Does
This component handles CPU behavior

***

# Game Agent Attack

### What it Does
This component handles attack and hitbox properties.
### Notable Fields
- **Atk Prop Layers**: The ScriptableObjects that define the hitbox data (knockback, damage, etc) for your character. Note: this does not include hitbox placement or size.
- **Config**: Miscellaneous configuration related to attacking.

***

# Game Agent Hurtset

### What it Does
This component handles your character's hurtset. Does not require any configuation (handled by the moveset).

***

# Game Agent Combat

### What it Does
This component handles various things related to attacking and being attacked.
### Notable Fields
- **Config**: Values relating to combat, including weight, getting launched, etc.
- **Ids**: **State Action** IDs for various things.
- **Clamp Damage Taken**: Check this to enable damage clamping.
- **Clamp Damage Taken At**: The damage to clamp at.

***

# Game Agent Grabs

### What it Does
This component handles getting grabbed.
### Notable Fields
- **Config**: Values relating to being grabbed.
- **Grabbed Escaped State Id**: **State Action** ID for when your character escapes being grabbed.

***

# Game Agent Colors

### What it Does
This component handles tinting the character.
### Notable Fields
- **Color Layers**: ScriptableObjects that contain data for what color the character should be tinted during certain events.
- **Material Tinters**: List of components that handle how your character is tinted.

***

# Game Agent FX

### What it Does
This component handles visual FX (particle systems and the like).
### Notable Fields
- **Fx**: controls which effects are played during certain events
  - **Spawn Parent**: Where effects will be spawned.
  - **Local FX**: Script that contains FX local to the character.
  - **Spawn FX Layers**: Prefabs that contain common FX.

***

# Game Agent SFX

### What it Does
This component handles SFX (for attacks, basic actions, and hitboxes).
### Notable Fields
- **SFX Layers**: Prefabs that contain SFX for both all characters and your character in particular.

***

# Game Agent Camera Info

### What it Does
This component handles camera behavior pertaining to your character.
### Notable Fields
- **Baseconfig**: Configuration for the component.
  - **Active Include**: Whether or not to have the camera track the character.
  - **Track Last Grounded**: Whether or not to track the character's last grounded position.

***

# Game Agent Skins

### What it Does
This component handles custom skins for the character.
### Notable Fields
- **Switch Objects**: Objects to switch.
- **Switch Textures**: Textures to switch.
- **Switch Meshes**: Meshes to switch.