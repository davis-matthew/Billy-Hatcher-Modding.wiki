To edit the enemies on a level, we use the set_ene_**[level]**.bin files.
Levels are named accordingly:
- green - forest
- blue - pirate
- red - dino
- purple - blizzard
- orange - circus
- yellow - sand
- last - palace

e.g. to edit the objects on palace 6, we open set_ene_last6.bin

Open the desired level in HxD. These object set files are in structs of 80 bytes total, and are big-endian.
![image](https://github.com/davis-matthew/Billy-Hatcher-Modding/assets/45373823/d983ce72-5ffb-48a0-8806-3ba694f817e0)

These structs line up 1:1 with the documentation in the [Set ID Spreadsheet](https://docs.google.com/spreadsheets/d/1h5lOcF_UVEHlMNJ8yX1YmY-X8gym5IVc4k8ycV1mYwU/edit?usp=sharing). Each line in the HxD is a new enemy.

Edit the fields and save your changes. Next time you load the stage, these changes will take effect. Depending on the level, some good spawn locations to quickly check your object are on the "Spawn Locations" tab of the spreadsheet.

