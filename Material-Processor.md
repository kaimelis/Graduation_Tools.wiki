![](https://github.com/kaimelis/Graduation_Tools/blob/master/Images/MaterialTool/MaterialFill.gif)
## What does it do?
Material processor gets the textures and assigns them to material depending on a type.
## How to use it?
First need to have a material in a same folder as your textures and prefab. 
Naming a material same as a prefab it would be applied to later is a nice touch. Not mandatory if it does not apply. 
Keep the material and textures in a same folder if you want this tool to work!
![](https://github.com/kaimelis/Graduation_Tools/blob/master/Images/MaterialTool/MaterialProject.PNG)

To open the editor window go to **TBS->Tools->Material Processor**

## Customize
To get the texture types, follow either these rules or change in code yourself!
The texture has to end with such letters to get the type correct.
**Albedo - **D
**Ambient Occlusion - **AO
**Metallic - **M
**Normal map - **N
It can be expanded easily if you go to MaterialProcessor script. 
The naming convention can be changed. All done in ProcessMaterial method.
![](https://github.com/kaimelis/Graduation_Tools/blob/master/Images/MaterialTool/MaterialTextureSetup.PNG)

To change the parent folder just change the folder path that is defined in MaterialProcessor script when Material list is created. _Shown in a picture_
![](https://github.com/kaimelis/Graduation_Tools/blob/master/Images/MaterialTool/ModelFolder.PNG)

# Assigning material to a prefab
![](https://github.com/kaimelis/Graduation_Tools/blob/master/Images/MaterialTool/PrefabProcess.gif)

## What does it do?
Autoamtically assign material to a prefab and its LODS.

## Editor mode only!