# Custom boot logo

With *Custom boot logo* turned on in the menu, OpenABL replaces the
manufacturer's logo at power-on with your own picture or animation. If it
finds no pictures, it shows the OpenABL wordmark.

## Setting it up

1. Make a folder called `logo` at the top of a drive the *Boot source* can
   use, such as the SD card's boot (FAT) partition: `\logo`.
2. Put one or more **uncompressed 24-bit or 32-bit BMP** files in it.
3. Draw them the way the device is held, not the way the panel is mounted.
4. Turn on *Custom boot logo* in the menu.

## One picture or an animation

- **One BMP** is shown centred on a black screen.
- **Several BMPs** play once as an animation, in file-name order, and the
  last frame stays on screen. Name them so they sort correctly, such as
  `000.bmp`, `001.bmp`, `002.bmp`.

The animation plays at 10 frames per second. To change that, add a text file
`\logo\fps` holding a number from 1 to 60.

## Making BMPs

With ImageMagick:

```bash
magick logo.png -type TrueColor BMP3:logo/000.bmp
```

To turn a short video into frames:

```bash
ffmpeg -i intro.mp4 -vf fps=20 -pix_fmt bgr24 logo/%03d.bmp
echo 20 > logo/fps
```