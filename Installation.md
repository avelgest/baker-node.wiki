## Releases

1. Download the latest baker_node ZIP file from the releases section (this should
be the file with a name like "baker_node_v0.x.x.zip" in the [latest release](../releases/latest)).
2. From the Add-ons section of Blender’s preferences click *Install...* and select 
the downloaded .zip file. 
3. Enable the add-on labelled “Node: Baker Node”.

## Source Code ZIPs

Installing from source is slightly more involved since Github will include 
hyphens in the root folder's name, which prevents Blender from enabling the add-on.

1. Navigate to Blender’s add-on directory (the scripts/addons/ folder in 
[Blender’s configuration directory](https://docs.blender.org/manual/en/latest/advanced/blender_directory_layout.html#platform-dependent-paths)
).
2. Open Blender and Install the add-on via the *Install...* button in the 
preferences, but don't enable it yet.
3. Look for a newly created folder named like "baker-node-main" in Blender's 
add-on directory and rename it to "baker_node" ensuring that there are no 
hyphens in the folder's name.
4. Refresh the add-ons in Blender's preferences and enable the add-on labelled
“Node: Baker Node”.