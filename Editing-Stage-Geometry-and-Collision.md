First, we need to convert the stage file into a workable format for blender.
Run the Aqua Model Tool.exe, go to Tools -> Other Sega Games -> Billy Hatcher .lnd, .mc2 to .fbx

![image](https://github.com/davis-matthew/Billy-Hatcher-Modding/assets/45373823/aeca74fd-243d-41ba-914c-4fd70f9df0ff)

and pick your desired stage file:
- green - forest
- blue - pirate
- red - dino
- purple - blizzard
- orange - circus
- yellow - sand
- last - palace

.lnd controls the rendering of the stage, .mc2 controls the collision.

This will create a folder **[file]**_out, which will contain the relevant .fbx files for the stage.

Next, we import the file into blender for edits.
Open blender, go to File -> Import-> FBX (.fbx)

![image](https://github.com/davis-matthew/Billy-Hatcher-Modding/assets/45373823/4af0c495-ca03-4df4-93bb-11b4a93fb364)

Choose the Block.fbx in the **[file]**_out folder you just created.
This will be a large 3D model, so to view the entire thing without render distance issues, press 'N' to bring up the Tool & View menu. Go to View, and change the End distance to 20000m.

![image](https://github.com/davis-matthew/Billy-Hatcher-Modding/assets/45373823/812636bc-a2df-4522-9202-1c9620267a57)

There are different viewport options for showing the textures, wireframe, etc. of the model in the top right.

![image](https://github.com/davis-matthew/Billy-Hatcher-Modding/assets/45373823/ad28e224-d1f0-4da9-9342-818b69dc5a1e)

Now, make all the desired edits to the stage in blender, and when you're done, export the altered version. (File -> Export -> FBX)

![image](https://github.com/davis-matthew/Billy-Hatcher-Modding/assets/45373823/0f19a87e-0c77-4c71-a9d5-09aee69a442d)

For .lnd, override the Block.fbx that exists in your **[file]**_out folder, and then use The Aqua Model Tool to recreate the .lnd (Tools -> Other Sega Games -> .lnd folder to Billy Hatcher .lnd)

![image](https://github.com/davis-matthew/Billy-Hatcher-Modding/assets/45373823/c848ba97-e97b-4a51-a070-44e9eea484ff)

For .mc2, just select the next option, .fbx to Billy Hatcher .mc2

![image](https://github.com/davis-matthew/Billy-Hatcher-Modding/assets/45373823/fe95e14c-8534-4a1e-b94e-e43e7aff6405)

Lastly, replace the existing .lnd or .mc2 file with this changed version and when you reload the stage it should be edited.