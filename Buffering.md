Buffering is handled in the native [avos](https://github.com/nova-video-player/aos-avos) multimedia engine. Files of particular interest are [stream.h](https://github.com/nova-video-player/aos-avos/blob/nova/Include/stream.h) and [avos_mp_video.c](https://github.com/nova-video-player/aos-avos/blob/nova/Source/avos_mp_video.c) where buffer sizes are currently hardcoded.

In stream.h MINDATA_SIZE defines the minimum buffer size before passing the video streams to the decoder.

Though there is a STREAM_DEFAULT_BUFFER_SIZE defined (LARGE version was for hard drive based devices) it seems not used.
Instead in avos_mp_video.c, 24MB is hardcoded:
```
stream_set_buffer_size(video->s, 24); // use less memory for NONLOCAL playback
stream_set_buffer_size(video->s, 24); // use less memory for S units
```
In order to debug `av.sh` script can be used and `av.sh smb` should display buffer used.
Buffer starvation should be handled via `av.sh dbghd` to check fill rate.

SMB buffer size is detailed in `Include/stream.h` with `STREAM_DEFAULT_BUFFER_SIZE`.
There is also the `StreamOverHttp.java` `BUFFER_SIZE`.
