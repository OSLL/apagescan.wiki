### Preparation for compiling
Run the following command  
`sudo apt install gcc-arm-linux-gnueabi`
### Compiling C-executable and moving it to device (pagemap example)
```
arm-linux-gnueabi-gcc -Ofast -static -march=armv7-a page_tool.c -o pagemap
adb push pagemap /data/local/testing/
```
> path shouldn't be like: /sdcard/*
### Launching C-executable on Android (pagemap example)
```
adb shell
/<path_to_exec>/exec <pid> <path_to_save_in_device>
```

