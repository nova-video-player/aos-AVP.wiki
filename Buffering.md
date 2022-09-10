Buffering is handled in the native [avos](https://github.com/nova-video-player/aos-avos) multimedia engine.

Audio and video data is buffered up to a total size of 24MB in `avos_mp_video.c`:
```
stream_set_buffer_size(video->s, 24); // use less memory for NONLOCAL playback
...
stream_set_buffer_size(video->s, 24); // use less memory for S units
```
In order to debug `av.sh` script can be used and `av.sh smb` should display current max buffer size.
Buffer starvation should be handled via `av.sh dbgv 2` to check fill rate.

In `stream.h` there is also `VIDEO_MINDATA_SIZE`, `STREAM_LARGE_BUFFER_SIZE`, `STREAM_DEFAULT_BUFFER_SIZE` and `static int stream_buffer_sec  = 64;`.