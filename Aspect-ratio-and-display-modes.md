Aspect ratio is the ratio of the video width in number of pixels by its height in number of pixels.

Common aspect ratios are 16:9, 4:3, 21:9.

NVP has 3 display modes:
- original: the video is scaled to its maximum to be viewed in full on the screen. This can result in black vertical or horizontal bars. This mode is intended to preserve a correct aspect ratio.
- full screen: the video is scaled to fill the entire screen (no black bars) resulting in some portion of the video not being displayed. This mode is intended to preserve a correct aspect ratio.
- stretched: the video is stretched to fill the entire screen and visible in full resulting potentially in a non correct aspect ratio.

MediaCodec sometimes output bad resolution thus rely on software decoder output

Known bugs: miproj

Issues are tracked here:
