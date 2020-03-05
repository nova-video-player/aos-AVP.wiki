* enable Android Debug Bridge (adb) through these steps: 
1. enable developer options: settings->about->build (click several times) until the message "You are now a developer" appears
1. enable ADB: settings->system preferences->developer options->enable ADB debugging
1. identify IP address in settings->network
1. have Android device and debug host connected to same local network
1. on host install Android SDK and debug tools
1. on host launch adb connect <Android device IP address> or connect to device via USB
* `av.sh` usage
* get nova specific logs: `adb logcat --pid=$(adb shell pidof -s org.courville.nova) -v color`