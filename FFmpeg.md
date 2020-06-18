FFmpeg is a great tool that allows for manipulation of videos and video frames, extracting of frames from a video, or generation of a video from individual frames.

## Creating video from series of images
It is easiest to create a video from a series of images if they are named sequentially (frame_0001.png, frame_0002.png, ...). We can accomplish this as follows:

`ffmpeg -framerate 30 -i frame_%04d.png OUTPUT_VIDEO.MP4`

or if we want to start with a specific image number:

`ffmpeg -framerate 30 -start_number 204 -i frame_%04d.png OUTPUT_VIDEO.MP4`

Note, the `-framerate` and `-start_number` options are included before the input.

If the width or height of your image is odd, you'll get an error like `height not divisible by 2`. To get around this, you can add `-vf "pad=ceil(iw/2)*2:ceil(ih/2)*2"` before <code>output_video.mp4</code>. This command pads your images with a row and/or column of black pixels to make width and height even by taking the ceiling of your width/height divided by two and multiplying it by two again. (From [this Stack Overflow thread](https://stackoverflow.com/questions/20847674/ffmpeg-libx264-height-not-divisible-by-2).)

#### Compatibility
To make the mp4 videos compatible with the largest variety of players, I include `-pix_fmt yuv420p` (I think it's needed to work in QuickTime). See [https://gist.github.com/jaydenseric/220c785d6289bcfd7366](https://gist.github.com/jaydenseric/220c785d6289bcfd7366) for a more in-depth discussion that also goes into webm videos. (For making videos that display on my website, I generate both mp4 and webm and include them both in the html.)

A final command I might use is
```
ffmpeg -f image2 -r $frameRate -i "$title"%06d.jpg -pix_fmt yuv420p -vf "pad=ceil(iw/2)*2:ceil(ih/2)*2" $dest/"$titleC.mp4"
```

I also have included `-f image2` as an initial argument, but it seems that `ffmpeg` [doesn't need it](https://en.wikibooks.org/wiki/FFMPEG_An_Intermediate_Guide/image_sequence).

## Extracting frames from a video
`ffmpeg -i video.mp4 -qscale:v 2 frames/%04d.jpg`

The `-qscale:v 2` sets the quality of the output frames to be highest (jpgs should be in the range 2-31).

Or for lossless output, you can use png (and don't need qscale), but these files are much larger (~10x).

Use higher-quality movies to extract images when available (MOV to jpg instead of MOV to mp4 to jpg). Not a huge difference but I notice it if I zoom in.

## Convert mov or avi to mp4

`ffmpeg -i video.mov video.mp4`

Automatically convert a group of movies:

```
for i in *.mov; do
  ffmpeg -i $i ${i%mov}mp4
  echo ${i%mov}mp4
done
```

## Trimming a video

Pick starting and ending times after `-ss` and `-t` and this script should do the trick.

```
videoName=$1
vidStripped=${videoName%.*}
echo $vidStripped

ffmpeg -i $videoName -ss 00:00:19 -t 00:00:26 -async 1 $vidStripped'_trimmed.mp4'
```

## Cropping a video
Use the crop filter:

`ffmpeg -i in.mp4 -q:v 1 -filter:v "crop=out_w:out_h:x:y" out.mp4`

or for a series of images:

`ffmpeg -i in_%04d.jpg -q:v 1 -filter:v "crop=out_w:out_h:x:y" out.mp4`

Where the options are as follows:

*out_w is the width of the output rectangle

*out_h is the height of the output rectangle

*x and y specify the top left corner of the output rectangle

The "-q:v 1" argument is there to preserve the video quality. The integer can be changed as described above.

## Compressing a video

```ffmpeg -i input.mp4 -crf 18 output.mp4```