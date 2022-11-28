# Summary of the conversion process

Original sources contains:
- File **space1999.txt** - tiles used in each room, with this format per each line:
     - X, Y, Layer, TILENAME | TILEFLAGS
- File **tileset.txt** - filenames associated to tiles, with this format per each line:
     -  TILENAME filename.bmp maskname.bmp
- Folder \Sources\game source\world\space1999tiles , containing all .bmp files for images and masks

To convert to Tiled format, we need single .png images with transparency rather than couples of .bmp files. This is the procedure used to create a Tiled game map from original Space1999 resources:

- Convert all .bmp images to .png images, because .bmp does not support transparency and requires masking, while .png supports transparent color
- Normalize the size of all images to 24 pixel, because original are sometimes 12 pixel large and other times 24 pixel large, but Tiled require one singole width
- Merge main .bmp file and mask .bmp file  into one single .png file with transparency
- Import all .png images as a new tileset in Tiled **(TBW descrizione, screenshots)**
- Export Tiled tileset as .json file "**s1999tileset.json**"

![image](https://user-images.githubusercontent.com/1620953/204231057-dc5ad8a0-feec-4623-9715-346109249892.png)


Now we have 3 files:
 - space1999.txt
 - tileset.txt
 - s1999tileset.json

By merging and processing these files, we obtain a game map in Tiled format. [oric2tileset.html](https://github.com/jumpjack/Space1999Adventure/blob/main/oric2tileset.html) file is used to do this. The process performed by this file is described in image below:

![image](https://user-images.githubusercontent.com/1620953/204235958-63275e2d-d513-44dc-9c34-71617ef0bb4e.png)




# Technical details

## Tiles size

Tiles have various sizes: width is always multiple of 12; height is apparently "free":

12x17 (w.bmp):

![image](https://user-images.githubusercontent.com/1620953/201062676-6014de36-331e-468e-a322-39154a6d503d.png)


12x40 (wall2panel.bmp):

![image](https://user-images.githubusercontent.com/1620953/201062515-54e9717f-5d63-4213-b973-65e4f0e502c1.png)


24x17 (stairS.bmp):

![image](https://user-images.githubusercontent.com/1620953/201062328-d5cfd433-7469-44ad-b99c-050d1ad00b2f.png)



The different widths "confuse" Tiled, which expect all tiles to have same widths, so images set should be modified to have all tiles of same width = 24, so as to fit in a Tiled map which expects 24x12 tiles.

## Converting images to standard size

This Imagemagick commandline doubles the width of an image without stretching it, but just adding empty space:

    convert w12.png  -background transparent -gravity west -extent 24x -format bmp  w24.bmp
    
Result:

![immagine](https://user-images.githubusercontent.com/1620953/201090954-56e52568-cd73-4430-83cd-b3577c02f244.png)

To apply to all images in a folder we shall use **mogrify**:

    mogrify  -background transparent -gravity west -extent 24x -format bmp -path . *.png


## Tiles transparency

Some tiles are also made of main image and transparency mask; to get a couple into a single .PNG image with transparency, ImageMagick can be used (in the mask, black is the transparent color.):

    convert image.png -alpha on \( +clone -channel a -fx 0 \) +swap mask.png -composite masked.png

Tiles are stored in /Sources/game source/world/; if an image named "filename.bmp" has a mask, there is a "filename-mask.bmp:

root.bmp:

![image](https://user-images.githubusercontent.com/1620953/201062875-dad32099-752b-46cb-9872-f82b9e5e317e.png)


root-mask.bmp:

![image](https://user-images.githubusercontent.com/1620953/201062950-acaf41ec-8e12-49cd-b568-05fb6295fe37.png)

Result:

![immagine](https://user-images.githubusercontent.com/1620953/201063826-bddb30b5-8263-4e3f-a029-96b37add5524.png)


This batch script for DOS performs all the needed transformations to get single tiles with transparency; "masked" and "final" folders must be present in the working folder:

```
@echo off
setlocal enabledelayedexpansion
for /f "tokens=1,2,3" %%a in (tileset.txt) do (
  set tilename=%%a
  set imagefullname=%%b
  set maskfullname=%%c
  set imagebarename=!imagefullname:~0,-4!
  echo Checking maskfullname
    IF EXIST !maskfullname! (
    echo Masking !imagefullname! ...
      ..\convert !imagefullname! !maskfullname! -alpha Off -compose CopyOpacity -composite masked\!imagebarename!.png
    echo Enlarging newimages\!imagebarename!-masked.png ...
      ..\convert  masked\!imagebarename!.png  -background transparent -gravity west -extent 24x -format png final\!imagebarename!.png
    )
  )
endlocal
```

## Converting the game map

Once all the new images with transparency are available, they can be imported into Tiled "as they are", into a new tileset; then we export such tileset as a .json file, which can be processed by [this HTML page](https://github.com/jumpjack/Space1999Adventure/blob/main/oric2tileset.html) to create a tilemap in Tiled format.


