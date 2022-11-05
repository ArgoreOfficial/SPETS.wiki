
<h1 size="30" align="center"> Importing Tutorial </h1>

In this tutorial we'll go through the basic steps of how to import a 3d model into Sprocket.

## Preparing the model

The first step is to have a model. You can make one yourself in a program like [Blender](https://www.blender.org/) or download one online. For this tutorial i will be using the default blender cube.

![image](https://user-images.githubusercontent.com/45431685/200119616-0518aebd-9674-4684-b714-3bd7e984b8e1.png)

For more complex shapes, such as a tank hull, it is recommended to tesselate the model before exporting. In blender this can be done by using a Triangulate modifier. For best result, set Minimum Vertices to 5. Then press Apply.

![triangulate](https://user-images.githubusercontent.com/45431685/200119730-f9bcaa62-b6f0-4d46-980d-fb6f51dfb597.gif)

## Exporting to the right format

Now export the model as a Wavefront(.obj) file. You can uncheck "Materials" as we won't be needing that.

![export](https://user-images.githubusercontent.com/45431685/200119995-1e94e58d-f329-4fb2-85a7-7e9d7e2f7f4c.gif)

## Importing using SPETS

Now if you haven't already, [download SPETS](https://github.com/ArgoreOfficial/SPETS/releases/latest/).

Open SPETS.exe and select "Import from OBJ" from the dropdown. Click Load and select your exported .obj file.

A new window should now have popped up. Select the faction you want to model in, if you're uncertain choose Default. Press Import and wait for it to finish loading. Your model might take longer to import depending on the file size.

![import](https://user-images.githubusercontent.com/45431685/200120665-fc2d7b2b-57c0-4297-bc91-97dd7e5199cc.gif)

## Loading the compartment

Now it's time to fire up Sprocket. Make sure you're in the correct faction and load the compartment. The model should now have appeared in game, wohoo!

You can now manipulate it as you would any other Freeform tank.

![load_comp](https://user-images.githubusercontent.com/45431685/200121336-95d45149-c922-4f92-b145-efb5d55d400b.gif)

