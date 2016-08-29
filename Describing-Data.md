The game loads content through data files found in the assets directory. This page describes how the data relates to each other.

### Animation image data
All images used in animations are ultimately loaded from the file `assets/spritesheets/image_data.xml`. This file specifies how all the other image and related data files are to be loaded.

#### `atlases`
This node has a list of `file` nodes as children where the `name` attributes are filenames of TexturePacker data files (atlases) exported with the packed texture. The atlas file and the associated texture are both found in the `assets/spritesheets/` directory.

#### `animations`
This node has a list of `file` nodes as children where the `name` attributes are filenames of animation CSV files exported from GraphicsGale. (Within the CSV files, the "File Name" values should match the names found within atlas files.)

If an animation is to be used as part of an animation group, add a `group` node with attributes `name` for the group name and `type` for the type this animation represents. Groups are determined from these nodes alone; there is no master group listing apart from the nodes here.

#### Other
Other data files, the atlases and the animation CSV files, are generated from TexturePacker and GraphicsGale respectively. You should not modify these files; however, it's not a bad idea to check that the image filenames in the atlases and CSV match.

### Entity data
Entities found in game are described in data files in `assets/entities`. The file `entities.xml` specifies all the other entities to be loaded through `file` nodes. If an entity is not listed here, it will not be recognized by the game engine.