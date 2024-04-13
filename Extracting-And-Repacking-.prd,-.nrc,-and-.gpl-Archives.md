First, let's go over what these are.

.prd files are PRS compressed archives exclusive to the Gamecube version of the game. There are a few archives that contain common data, but otherwise each mission is separated into its own .prd. While the PC version combines the contents of these, as much of the stage data is duplicated among them, the GC version contains independent copies of all stage data. As a result, on the Gamecube version each mission of each area could have entirely unique stage models, textures, etc.

.nrc files are .prd files which aren't PRS compressed. Decompressing a prd results in one of these, though this is handled in memory and the user will never see this normally. There is one loose one in the final game, but some prototype builds use them instead of .prd files.

.gpl files are archives that contain textures. There is a single one in the final game within the .nrc file and it contains the main set of egg textures used ingame.

Aqua Model Tool has options for handling all of these formats. No special consideration is needed for repacking .prd or .nrc files, but .gpl files must only contain consecutively numbered textures. The tool will automatically account for duplicate texture data and consolidate accordingly. As it is only a Gamecube game and these textures are seemingly loaded in every stage, it's probably best practice not to go crazy with unique textures here to allow mission mods more room.

![image](https://github.com/davis-matthew/Billy-Hatcher-Modding/assets/11241286/cc0a11ed-4fcc-4e40-b306-88aee7ef299a)
