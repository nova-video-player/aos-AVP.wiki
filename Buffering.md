Buffering is handled in the native [avos](https://github.com/nova-video-player/aos-avos) multimedia engine. Files of particular interest are [stream.h](https://github.com/nova-video-player/aos-avos/blob/nova/Include/stream.h) and [avos_mp_video.c](https://github.com/nova-video-player/aos-avos/blob/nova/Source/avos_mp_video.c) where buffer sizes are currently hardcoded.
In stream.h MINDATA_SIZE buffer before video sent to decoder
STREAM_DEFAULT_BUFFER_SIZE not used?
Avos_mp_video.c 24 en dur check history
stream_set_buffer_size(video->s, 24); // use less memory for NONLOCAL playback
stream_set_buffer_size(video->s, 24); // use less memory for S units
Avsh smb to display
Debug buffer starvation
We are not using using no_sleep to buffer by block
DBGH to see fill rate
DBGS for streaming
