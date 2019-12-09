Here are some tips and tricks on ImageMagick. While you may be able to accomplish these tasks faster for a single image in Inkscape or Gimp, ImageMagick is very convenient for scripting to apply to many images at a time. See the page on Bash scripting for help with the syntax of Bash scripts.

## Cropping images
Official documentation: [http://www.imagemagick.org/Usage/crop/#crop](http://www.imagemagick.org/Usage/crop/#crop)

Basic syntax for the terminal or a bash script:

`convert originalImage.png -crop 400x300+50+10 croppedImage.png`

The crop string is `[width]x[height]+[x-offset]+[y-offset]`. The offsets refer to how far from the left or top edges to set the top left corner of the cropped image. (Note that images often have this reversed coordinate system where y increases as you move down the image, being 0 at the top.)

A common task is to crop images from an experiment where you want to center the image on a point of interest (say the point where a bubble bursts at a surface before making jet drops). This can be done in a bash script with

```
# Cropped image dimensions
cropWidth=100
cropHeight=400

# Coordinates to center on
xc=393
yc=479
yBelow=20
# Center for x direction, but only include 20 pixels below yc (for jet drops, we aren't interested below the surface)

# Calculate parameters for crop string
xShift=$[xc-cropWidth/2]
yShift=$[yc+yBelow-cropHeight]
# Remember that y increases downward, hence the image will run from y=yShift (top border) to y=yc+yBelow (bottom border)

# Make a folder for cropped images (-p flag suppresses error message if directory already exists)
mkdir -p cropped

for img in *.jpg
do
  convert $img -crop $cropWidth'x'$cropHeight+$xShift+$yShift cropped/$img
  # Quotes are needed around 'x' to separate from cropWidth variable
done
```

## Combining a series of images with Montage

`montage` is a useful tool that tiles images in a rectangular array (`$nCol'x'$nRow` columns and rows). Give spacing in pixels in each direction after the `-geometry` tag.

Simple example:
```
montage -mode concatenate -tile 3x1 11.jpg 11a.jpg 12.jpg -geometry +1+1 $fileName.jpg
```

or take advantage of the `{a..b}` trick:
```
montage -mode concatenate -tile 5x1 crop/{2..6}0kV.JPG -geometry +1+0 $fileName.jpg
```