# Baker Node
![Four baker nodes with different target types](https://github.com/avelgest/baker-node/assets/111190478/4c5ae06f-e2f1-4838-bf7f-83669f0ee522)

*Baker nodes with different target types set*

## Inputs
### Color
The value to bake. Can be connected to a scalar, color, or vector socket.

### Alpha In
The alpha to bake. Not available for the *Sculpt Mask* target type.


## Properties
### Target Type
The type of target and how to bake to it.
- **Image (UV)**: Bake to an image using the active object's UV map.

- **Image (Plane)**: Bake to an axis-aligned plane using co-ordinates between 0 and 1. 
Useful for creating masks/textures for brushes.

- **Color Attribute** - Bake to a color attribute on the active object.

- **Sculpt Mask** - Replace or modify the active object's sculpt mask.

### Synced
If *Synced* is checked then baking this node triggers the bake of all other baker nodes in the node
tree for which *Synced* is also checked (excluding muted nodes). 

In other words when a synced node is baked all other synced baker nodes in the material will also be baked.

### Target Image
The image data-block to bake to when **Target Type** is *Image (UV)* or *Image (Plane)*.
If this is blank and [[Create Missing Targets|Add-on-Preferences#create-missing-targets]] is enabled then 
an image will be created automatically when the node is baked.

### UV Map
*Image (UV)* only. The name of the UV map to use when baking.
If this is blank or invalid then the object's currently active UV map is used.

### Alignment
*Image (Plane)* only. Which axes the plane should be aligned with. This can be *XY*, *XZ*, or *YZ*.

### Color Space
For *Image (UV)* or *Image (Plane)*. Identical to the setting on an **Image Texture Node**. 

The color space of the target image. This should generally be *Non-Color* when a scalar or vector 
socket is connected to the node's input. 

If this property can't be edited then target image may have unsaved changes. Either save the image
or discard the changes (e.g. by using *Discard Image Changes* in the node's context menu). 

### Target Attribute
*Color Attribute* only. The name of the color attribute to bake to.

If a color attribute with this name does not exist on the active object 
then it will be created automatically when then node is baked.
If this is left blank and [[Create Missing Targets|Add-on-Preferences#create-missing-targets]]
is enabled then it will be set to a unique value before baking.

### Operation
*Sculpt mask* only.
How to combine the existing sculpt mask with the result of the bake.
This can be **Replace**, **Add**, **Subtract** or **Multiply**.
*Replace* is the default and completely replaces the existing mask.

### Grayscale Method
*Sculpt mask* only.
How to convert the color input into a grayscale value.
This can be **Average**, **Luminance** or **Red**

## Additional Settings
Settings that can be viewed and changed by clicking the gear icon to the right of the **Target Type** box.

### Bake Samples
The maximum number of samples that Cycles should use when baking.
Defaults to the value set in the [[add-on preferences|Add-on-Preferences#default-samples]].

### Object
If set then this object is used instead of the active object when baking. 
Ignored if **Target Type** is *Image (Plane)*.

## Outputs
### Baked Color
*Image (UV)* or *Color Attribute* only.

RGB color from the node's bake target. This behaves as if the node were an *Image Texture Node* 
(for an *Image (UV)* target) or a *Color Attribute Node* (for a *Color Attribute* target).

### Baked Alpha
*Image (UV)* or *Color Attribute* only.

Alpha from the node's bake target. Behaves similarly to *Baked Color*

### Preview
*Sculpt Mask* only.

Can be connected to the *Surface* socket of a *Material Output* node to display a preview of 
what the sculpt mask will look like after baking with the *Operation* set to *Replace*.