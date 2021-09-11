## File compression format
.hmap files are actually .zip files. You can open unzip them using regular programs like WinZip and compress/uncompress them using libraries like [minizip-cpp](https://github.com/tfussell/miniz-cpp).

![](https://i.ibb.co/n7HGJ0v/hmap.png)

Inside the .hmap/.zip file, you will find two files:
1. Descriptor.hmd
2. Save.hms

Both those files are actually XML.

![](https://i.ibb.co/BczVMX0/xml.png)

Using any XML reader library like [Tiny-XML2](https://github.com/leethomason/tinyxml2) you can parse those files. 

## Bitmaps

The most interesting file is Save.hms that contains the actual map data. If you open it you will notice that it holds several XXX.bytes fields. These fiels are bitmaps, that means that they represent a texture.

![](https://i.ibb.co/rFnkJpq/bitmap.png)

Do not panic, only two steps are actually needed to read this data:
1. Decode from Base64 using a library like [base64](https://github.com/terrakuh/base64)
2. Uncompress from the PNG format using a library like [stb](https://github.com/nothings/stb)

How can we know? 
1. The "Length" field does not match the size of the data so we could guess that some 7 bits encoding was used (couldn't directly store binary as it's a text file anyway) so base64 was one of the easiest and the most common pick.
2. The data starts with "iVBOR". Once decoded, it stands for "PNG".

### ElevationTexture

Bits: 0x0000000F

> Height index. Seems that only values in range [2-8] are actually used.

Bits: 0x0000001F

0. _unused_
0. _unused_
0. Ocean
0. Shallow water
0. Sea level+1
0. Sea level+2
0. Sea level+3
0. Sea level+4
0. Sea level+5
0. _unused_
0. _unused_
0. _unused_
0. _unused_
0. _unused_
0. _unused_
0. _unused_

Bits: 0x00000F00

> Tile type. Seems like value '0' is unused.

0. _unused_
0. Coastal Water
0. Dry Grass
0. Forest
0. Lake
0. Mountain
0. Snowy Moutain
0. Ocean
0. Prairie
0. Rocky Field
0. Rocky Forest
0. Sterile
0. Stone Field
0. Wasteland
0. Woodland

### ZonesTexture

> Territory index in **TerritoryDatabase**

Bits: 0x000000FF

### LandmarksTexture

> Territory index in **LandmarkDatabase**

Bits: 0x000000FF

### POITexture

Bits: 0x000000FF

> Strategic Resources.

25. Horse
25. Copper
25. Iron
25. Coal
25. Salpetre
25. Oil
25. Aluminium
25. Uranium

> Luxury Resources.

33. Salt
33. Sage
33. Coffee
33. Tea
33. Saffron
33. Dye
33. Ebony
33. Marble
33. Obsidian
33. Silk
33. Incense
33. Porcelain
33. Pearls
33. Gold
33. Gemstone
33. Ambergris
33. Papyrus
33. Lead
33. Mercury
33. Silver

> Other Resources.

33. Weapon

### NaturalWonderTexture

Bits: 0x0000000F

> Index of the natural wonder between 0 and 13. A wonders can occupy several map cells.

0. "DanakilDesert",       
0. "GreatBarrierReef",    
0. "GreatBlueHole",       
0. "HalongBay",           
0. "KawahIjen",           
0. "LakeBaikal",          
0. "LakeHillier",         
0. "MountEverest",        
0. "MountMulu",           
0. "MountRoraima",        
0. "MountVesuvius",       
0. "PeritorMorenoGlacier",
0. "Vinicuna",            
0. "Yellowstone",         

### RiverTexture

### VisibilityTexture

### MatchingSeedTexture
