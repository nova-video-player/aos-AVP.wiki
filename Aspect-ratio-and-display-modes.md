Aspect ratio is the ratio of the video width in number of pixels by its height in number of pixels.

Common aspect ratios are 16:9, 4:3, 21:9.

NVP has 3 display modes:
- original: the video is scaled to its maximum to be viewed in full on the screen. This can result in black vertical or horizontal bars. This mode is intended to preserve a correct aspect ratio.
- full screen: the video is scaled to fill the entire screen (no black bars) resulting in some portion of the video not being displayed. This mode is intended to preserve a correct aspect ratio.
- stretched: the video is stretched to fill the entire screen and visible in full resulting potentially in a non correct aspect ratio.

In order to compute the surface size to display the video that might be larger than the screen size (SurfaceController.java), the program relies on the resolution probed by ffmpeg and not MediaCodec.
Indeed, though enforced by CTS testing, some non certified Android TV boxes might have MediaCodec sometimes output bad resolution (e.g. some Rockchip implementations) resulting in incorrect aspect ratio.

It is worth noting that recent Android 9 Philips Android TV (e.g. 65PUS7304) behaves strangely and rely on a bad implementation. These TV hardware codec add black top and bottom bars systematically such that a 1920x800 video looks compressed vertically (ends up with a video height of 592=800*800/1080). In order to have a correct aspect ratio on this TV one should surprisingly use the stretched mode. The horridious stretched mode introduced is meant to enable Philips TV users with a solution to get a correct aspect ratio. Bad implementations leads to bad compromises.

Another peculiar behavior is experienced on the Mi laser projector in full screen mode which results in always in a stretched image displayed. The current interpretation is that the MediaCodec refuses to scale the image on a resolution higher than the screen size resulting in this unfortunate effect. This issue is not present on the MiBoxS though also based on amlogic CPU.

Investigations are tracked here: https://github.com/nova-video-player/aos-AVP/issues/258
