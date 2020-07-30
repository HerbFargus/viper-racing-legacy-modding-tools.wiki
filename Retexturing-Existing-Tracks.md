This guide will show you how to retexture existing viper racing tracks.

### Decompiling:

First you need to get the decompiler tools located on the decompiler branch of this repository. It contains the following tools:

- convert.exe
- rescrack.bat
- rescrack.exe
- tex2tga.bat

You edit `rescrack.bat` to include the `.trk` file located in the default track location `C:\Sierra\Viper Racing\Data`

This is the filename index for the 8 Viper Racing tracks:

|  Track Name  | Track Filename |
|:------------:|:--------------:|
|    Bemidji   |   bemidji.trk  |
|  Castlegreen |   heaven.trk   |
|  Silverdale  |   uptown.trk   |
| Ridge Valley |  hastings.trk  |
|    Dayton    |    limbo.trk   |
|    Dundas    |   dundas.trk   |
|  Sunset Mesa |   nfield.trk   |
|  Rock Island |   kenyon.trk   |


The `rescrack.bat` file calls `rescrack.exe` which extracts all of the track's parts, it then calls the `tex2tga.bat` which calls the `convert.exe` to convert the `.tex` files to `.tga` files which can be edited in software like photoshop or gimp.

You'll need to do the inverse of this process when recompiling your textures back into a working track. so you'll need to convert the modified `.tga` files to `.tex` files, and then compile all the pieces back together into a working track.

### Recompiling:

Since we are replacing the textures with the existing filenames we only need two tools to recompile the track:

- compile-track.bat
- MKRES.EXE

The `compile-track.bat` calls `MKRES.EXE` and the decompiled `reslist.txt` which includes all the essential textures and track fixtures (note you'll need to manually remove the nul values in notepad++ of this file in order for it to compile properly). You can rename the retextured track by modifying the `compile-track.bat`. If you did everything correctly it should generate a `.tra` file that you can load into `trackman.exe`







