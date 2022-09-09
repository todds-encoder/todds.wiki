png2dds can be used to emulate how RimPy converts textures with this command:

`png2dds.exe -f BC1_ALPHA_BC7 -o -vf -r Textures -t -v "C:\Program Files (x86)\Steam\steamapps\workshop\content\294100"`

The format BC1_ALPHA_BC7 indicates that files without transparency should be encoded as BC1, while files with transparency should use BC7.

With -o, png2dds will overwrite existing DDS. Remove -o if you prefer png2dds to ignore files which have already been encoded.

-vf Flips the image vertically, which is required for RimWorld textures.

-r is used to filter PNGs. In this case it will only encode files in a path containing the word “Textures”.

-t will show the total time spent encoding textures, and -v will show a progress indicator.

**Important note:** Currently png2dds does not know which mods are currently in your modlist. It will convert textures for all of your current subscriptions.

You can use `png2dds.exe --help` to check the full list of options that png2dds provides.