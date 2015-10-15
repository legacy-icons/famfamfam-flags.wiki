**Note:** This page was adapted from the [original FAQ wiki page][1] on Google Code.

# Sections

- [ImageMagick](#imagemagick)
  - [Commands](#commands)

# ImageMagick

I am using [ImageMagick][2] and below is a list of the commands I have used to create the different "new" icons.

    C:\Git\famfamfam>"C:\Program Files\ImageMagick\convert.exe" --version
    Version: ImageMagick 6.5.6-6 2009-09-28 Q16 OpenMP http://www.imagemagick.org
    Copyright: Copyright (C) 1999-2009 ImageMagick Studio LLC

## Commands

Create the "bullet" files (caution: this replaces the original file):

    mogrify -resize 8x8 *.png

Add "bullets" to an icon:

    composite -geometry +8+8 "8x8/bullet.png" "icon.png" "icon_bullet.png"
    composite -geometry +6+6 "10x10/bullet.png" "icon.png" "icon_bullet.png"

"Colorize" an image to another color:

    convert icon.png +level-colors red, icon_red.png

Convert between image types:

    convert icon.gif icon.png

Batch convert all PNG files to GIF:

    mogrify -format gif *.png

"Fade" an icon (see scripts/fade.php):

    php fade.php -f *.png

Generate montage images:

    montage -geometry +4+4 *.png montage.png

  [1]: https://code.google.com/p/famfamfam/wiki/FAQ
  [2]: http://www.imagemagick.org/