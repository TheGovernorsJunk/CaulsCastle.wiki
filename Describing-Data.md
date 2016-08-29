The game loads content through data files found in the assets directory. This page describes how the data relates to each other.

### Animation image data
All images used in animations are ultimately loaded from the file `assets/spritesheets/image_data.xml`. This file specifies how all the other image and related data files are to be loaded.

#### `atlases`
This node has a list of `file` nodes as children where the `name` attributes are filenames of TexturePacker data files (atlases) exported with the packed texture. The atlas file and the associated texture are both found in the `assets/spritesheets/` directory.

#### `animations`
This node has a list of `file` nodes as children where the `name` attributes are filenames of animation CSV files exported from GraphicsGale. (Within the CSV files, the "File Name" values should match the names found within atlas files.)

If an animation is to be used as part of an animation group, add a `group` node with attributes `name` for the group name and `type` for the type this animation represents. Groups are determined from these nodes alone; there is no master group listing apart from the nodes here.