### Create Track Thumbnails

Tools needed:

- MKSTAMP.EXE
- tga2stp.bat

There are 3 places for track thumbnails:

- Trackman
- Track Selection
- Track Details

#### Trackman:

Create a jpg with the dimensions 257x305

#### Track Selection:

1. stp file must be the same name as the track
2. Dimensions must be exactly 180 pixels wide x 120 pixels high
3. With a hex editor edit the first line in the new stp file by deleting all characters to the left of !IGM,
so the first line begins with
!IGM
4. Put this file into your "data" folder with your track.

#### Track Details:

If you are making a Trackmap.stp file to replace the one in the main working folder here,
the uncompressed 24 bit tga file must be the correct size of 390 x 226 pixels as 
shown in the Trackmap.tga example in this folder.
In this case when you make the Trackmap.stp you DO NOT do step 3 and 4 as above.