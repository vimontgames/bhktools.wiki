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
2. Uncompress from the PNG format using a library like [stp](https://github.com/nothings/stb)

How can we know? 
1. The "Length" field does not match the size of the data so we could guess that some 7 bits encoding was used (couldn't directly store binary as it's a text file anyway) so base64 was one of the easiest and the most common pick.
2. The data starts with "iVBOR" that is typical, if you google it you will see that it's typical of a .png file, and once decoded it will stand for "PNG".

