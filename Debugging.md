# ADB logs
* enable [Android Debug Bridge (adb)](https://developer.android.com/studio/command-line/adb) through these steps: 
1. enable developer options: settings->about->build (click several times) until the message "You are now a developer" appears
1. enable ADB: settings->system preferences->developer options->enable ADB debugging
1. identify IP address in settings->network
1. have Android device and debug host connected to same local network
1. on host install Android SDK and debug tools
1. on host launch adb connect <Android device IP address> or connect to device via USB (does not require any `adb connect` command)
1. set the android serial so that no `-s` argument is required on adb: `export ANDROID_SERIAL="IDOFMYDEVICE"` where `IDOFMYDEVICE` is identified via `adb devices`
* for amazon firestick devices some instructions are provided there to set up adb https://developer.amazon.com/fr/docs/fire-tv/connecting-adb-to-device.html
* get nova specific logs via [logcat](https://developer.android.com/studio/command-line/logcat) under linux: `adb logcat --pid=$(adb shell pidof -s org.courville.nova)`
* get nova specific logs via [logcat](https://developer.android.com/studio/command-line/logcat) under windows skip the pid part (this will provide all the logs of the platform and not only nova): `adb logcat`
# Multimedia debugging
* multimedia native core can be debugged via options using CLI tool [av.sh](https://github.com/nova-video-player/aos-AVP/blob/nova/av.sh)
* video `av.sh dbgv 2` (look at buffer fill [  0%])
* buffer size `av.sh smb`
* stream `av.sh dbgs 2`
* others `dbgcv dbgp dbgmng dbgsub dbgy dbgm dbgca`
* audio `av.sh dbgca 2`

