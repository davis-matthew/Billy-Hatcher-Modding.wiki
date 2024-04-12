If you are interested in assisting the modding efforts, one problem which could use more hands is reverse engineering the set structure data for the game.

There's 4 types of set data:
- object (obj)
- enemy (ene)
- camera (cam)
- design (design)

Currently, we have started documenting the behavior of these on the [Set ID Spreadsheet](https://docs.google.com/spreadsheets/d/1h5lOcF_UVEHlMNJ8yX1YmY-X8gym5IVc4k8ycV1mYwU/edit?usp=sharing). 

To help:
1. First, pick an set ID that appears undocumented (most are). Post in the modding chat in the discord that you intend to investigate that, just so there's not repeated work.
2. Next, find some notable examples of the usage in the game. I wrote a script for that (tools/set_ID_finder.py), but I usually just go off of where I know they exist in the game. I'll probably make a more useful script for this soon.
3. Through comparing and contrasting values of where the set ID is used in the game, you can discern what the important fields for that set ID are. Then, through experimentation with different values, you can usually figure out what the options are or what that value controls.
4. Report your findings in the modding channel and I'll add them to the spreadsheet.