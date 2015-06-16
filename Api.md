# IsoMetric
Description:

It's the mainclass. Every project need to create an instance of this class. It stores all layers and configurations of a project.

## Properties
### canvas
Type: Instance of IsoCanvas

Description:

Instance of IsoCanvas.

### config
Type: Instance of IsoConfig

Description:

Instance of IsoConfig.

### direction
Type: number

Description:

Sets the directions of all layers to the specified direction. Possible values are: 

* IsoMetric.FRONT
* IsoMetric.BACK
* IsoMetric.LEFT
* IsoMetric.Right

If you use this feature the tiles in your tileset have to have a specified order.

Example:

* F = Front
* L = Left
* R = Right
* B = Back
* Number = The tile shown from the specified direction

`_____________________________________`

`| 1 F | 2 F | 3 F | 4 F | 1 L | 2 L |`

`_____________________________________`

`| 3 L | 4 L | 1 R | 2 R | 3 R | 4 R |`

`____________________________________`

`| 1 B | 2 B | 3 B | 4 B |_____|_____|`

`_____________________________________`

### drawer
Type: Instance of IsoDrawer

Description:

Instance of IsoDrawer.

### frameCount
Type: number

Description:

Th number of frames which drawn in one second.

### frameTime
Type: number

Description:

The time you need to draw one single frame.

### input
Type: Instance of IsoInput

Description:

Instance of IsoInput.

### FPS
Type: number

Description:

The frames per second.

### layers
Type: Instance of IsoLayers

Description:

Instance of IsoLayers.

### tileSets
Type: Instance of IsoTileSets

Description:

Instance of IsoTileSets.

## Methods
### constructor
Parameter: windowOptions: Object (optional)

Return: nothing

Description:

Creates a new instance of IsoMetric. It stores the configuration and creates an new canvas-element.

### update
Parameter: none

Return: nothing

Description:

Starts a new loop for drawing.

### setDirection
Parameter: direction: number

Return: nothing

Description:

Sets the global direction of all layers. Possible values are:
* IsoMetric.FRONT
* IsoMetric.LEFT
* IsoMetric.RIGHT
* IsoMetric.BACK