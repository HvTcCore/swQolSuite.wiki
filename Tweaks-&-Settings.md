# [Unofficial] swQolSuite wiki. Original wiki (PieKing1215) [here](https://github.com/PieKing1215/swQolSuite/wiki)

**Reset to Default** - Resets all settings to the default modded values.<br/>
**Reset to Vanilla** - Resets all settings to the default vanilla values.

**Load Config** - Loads saved config from the `swQolSuite.toml` file next to the game exe (if present).<br/>
**Save Config** - Saves all settings to the `swQolSuite.toml` file next to the game exe.<br/>
*The config file is also loaded on injection if present.*

# Editor

### Editor Camera
Settings to adjust the speed of the editor free camera. Separate settings for base speed, shift speed, and control speed.

### Disable Placement Support Check
If enabled, disables the check for a supporting surface when placing parts (eg. pipes, wedges don't need to connect).

### Disable Merge Check
If enabled, disables the check for a connecting surface when merging two subgrids (ie. lets you merge grids even if they're not connected).

### Show Hidden Components
If enabled, the editor component picker will include components marked as hidden (mainly deprecated ones).<br/>
Changing this setting requires reloading the save/world to apply.

### Unlock Microcontroller Size **[InTest, added in v0.2.3-u.5 & v0.2.3-XG.1]**
If disabled, allows to load/edit/save microcontrollers with any(?) size. But resizing when disabled will reset mc size to original 6x6.<br/>
If enabled, allows to set min-max size for mc editor sliders (limited by now 1-64). The above is also allowed.<br/>
Both variants do not expand the field for placing nodes (still limited original 8x8 filed, but already placed outside the field nodes are not resets).
#### ⚠️ BUG WARNING (Game limit, Unfixable):<br/>
If you use "Unlock Microcontroller Size" - _`do not`_ paint microcontrollers with multiple colors if their dimensions multiply to _`900+`_ surfaces (e.g., 30x30, 50x18, 25x36, etc.);<br/>
Use a `single solid color` to prevent `crashes`.

### Shift Copies Transform **[Partially fixed in v0.2.3-u.5 & v0.2.3-XG.1]**
If enabled, holding Shift while using Ctrl+Click to copy a component will also copy the component's rotation/mirroring.<br/>
If Placement Transform Editing is enabled, it copies the full (XML) transform.

### Placement Transform Editing
If enabled, allows editing the transform (like in XML) of the component being placed, either in the UI or with Numpad 0-9 (& Alt).<br/>
See [`Editor Placement Transform`](#editor-placement-transform) below.

# Experimental (!Xenograft branch!)

### SWRIPE - Illegal Property Editor
Main switch for ported functions from [SWRIPE](https://github.com/MaxPain09/Stormworks-Realtime-Illegal-Property-Editor) tool.<br/>
If enabled - shows options for it.

### Capture Mode (F3)
Enable this option and use the block settings editor in game to be able to edit properties for some blocks (automatic capture and display of compatible fields).<br/>
To edit showed fields you need deselect block in game or use [`Prevent property writes`](#prevent-property-writes) option.

### Prevent property writes
If enabled, allows to edit block parameters without deselecting it in game and prevent reset already xml-ed parameters in other blocks you select.<br/>
(It disables writing/clamping and sliders for blocks with supported options, so they will not work until the option is disabled).

### Instant update
If option disabled, you need to use "Apply" button to apply edited parameters.<br/>
If option enabled, changed parameters are applied immediately.

### Show captured addresses
If enabled, shows captured addresses for selected block. This option needed mainly for debugging

# Performance

### Map Sleep
There's normally a 10 millisecond sleep in the map render code, which makes it very laggy.<br/>
This setting lets you change or remove that.

### Fast Main Menu Fade
Speeds up the main menu fade out/in when loading a save or returning to main menu (speeds up loading since it waits for the transition to end before starting).

### Skip Loading Finish Animation
Normally when loading into or exiting a world, once the loading finishes, the progress bar animates from its current percentage to 100%.<br/>
The animation is purely visual but it waits for it before spawning you in.<br/>
This tweak skips the animation so you start spawning immediately once ready.

### Multithreaded Loading *(experimental!)*
When loading into a world/save, splits the rom (assets) loading function onto another thread, which reduces load time by ~40%.<br/>
I haven't had any issues using this but it's possible there's edge cases/side effects I missed.

# Other

### Disable Minimize on Focus Lost
Disables the window automatically minimizing when it loses focus in fullscreen.<br/>
Turning fullscreen off and back on while this is enabled also fixes the window being forced on top of all other windows.

### Force Borderless Fullscreen [May be not stable]
Changes fullscreen to open as borderless instead of exclusive.<br/>
You need to toggle fullscreen off and on for it to update.

### Dev Mode
Enables developer tools on the main menu (requires reopening the main menu).

### Editor Placement Transform
The grid of numbers allow you to edit the 3x3 rotation matrix of the component being placed (same as in xml).<br/>
You can also increment (or hold Alt to decrement) using the Numpad keys (make sure NumLock is on).<br/>
Numpad 0 resets the matrix.