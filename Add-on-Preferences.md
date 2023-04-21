# Add-on Preferences
![The add-on's preferences panel](https://user-images.githubusercontent.com/111190478/233606789-0d6212c0-d3f9-4408-9021-0761ddf3c880.png)

### Bake in Background
Perform baking in the background for Blender versions that support it.
If this is unchecked then the interface will be unresponsive whilst baking.

### Default Samples
New baker nodes will have their [[Bake Samples|Baker-Node#bake-samples]] property set to this value.

### Device
The device Cycles should use when baking.
- **Default**: Use the device set in the scene's render settings.
- **CPU**: Use the CPU.
- **GPU**: Use the GPU compute device.

### Use NumPy
Use the NumPy library (if available) when handling large arrays. 
Can significantly speed up baking to sculpt masks with high-poly meshes.

### Create Missing Targets
Automatically create target images or color attributes if the target of a baker node is left blank.
The settings used when creating the image/color attribute can be set in the **Automatic Target Settings**
section under this property.


