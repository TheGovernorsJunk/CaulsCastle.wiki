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

An entity XML file represents the data for a particular kind of entity found in the game. Each must have a root `entity` node with a `name` attribute that identifies the type of entity. No two entities can share the same name.

The node `animationgroup` is a child of `entity`. Its `value` value specifies which animation group to use as specified in `image_data.xml` (I realize the attribute name is inconsistent--the attribute will probably be named `name` in the future).

### TMX
Tiled outputs its data into TMX files. For convenience, they should be saved as XML for easy reading.

The game loads entities through a specially named layer called "Entities." All objects in the Entities layer must have a type that specifies what kind of entity it is. This matches the value given for the `name` attribute of an entity XML root.

### Sample Entries
Here's a sample of what data might look like for a gargoyle creature with its own animations.

In Tiled, give the type of the entity as the object type. Make sure the object is in the Entities layer.
[[https://github.com/TheGovernorsJunk/CaulsCastle/blob/master/assets/misc/gargoyle_entity.PNG|alt=tiled_object_screenshot]]

    -- assets/entities/entities.xml
    <entities>
      <file name="gargoyle.xml" />
      ...
    </entities>

    -- assets/entities/gargoyle.xml
    <entity name="gargoyle">
      <animationgroup value="gargoyle_anims" />
      ...
    </entity>

    -- assets/spritesheets/image_data.xml
    <image_data>
      <atlases>
        <file name="gargoyle_atlas.xml" /> <!-- references a TexturePacker atlas -->
        ...
      </atlases>
      <animations>
        <file name="gargoyle_idle_down.csv"> <!-- references GraphicsGale exported CSV -->
          <animationgroup name="gargoyle_anims" type="idle_down" />
        </file>

        <file name="gargoyle_walk_left.csv">
          <animationgroup name="gargoyle_anims" type="walk_left" />
        </file>
        ...
      </animations>
    </image_data>