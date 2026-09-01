Tools:

First you need to get the decompiler tools located on the Retexture>decompiler branch of this repository. It contains the following tools:

- convert.exe
- rescrack.bat
- rescrack.exe
- tex2tga.bat

You also need the following software

- 3DSimED
- Blender

Steps:

in order to create a 3D model you can work with from the existing game data:

- decompile your .trk file into it's respective components
- open the .grf file in 3DSimED
- export the track as an object and keep the textures
- copy your .tga texture files from your decompilation to wherever you save the .obj file
- open the resulting .mtl file and replace all the .tex references with the .tga

- import the .obj into blender
- export as a .glb file if you are wanting to use it for 3D web tools or unity integrations.