
How to list available devices
```
ffmpeg -hide_banner -loglevel error -devices
```
![Screenshot from 2022-03-19 23-53-55](https://user-images.githubusercontent.com/69444682/159130623-9f908a93-41ae-4c47-bc15-156a4571c2bf.png)

How to checks formats
```
ffmpeg -hide_banner -loglevel error -formats
```
![Screenshot from 2022-03-19 23-54-52](https://user-images.githubusercontent.com/69444682/159130651-47a5e621-5391-4126-85fc-0056f6df4661.png)


```shell
ffmpeg -loglevel error ^
-f dshow ^
-i video="USB Video Device":audio="Microphone (USB Audio Device)" ^
-vcodec libx264 ^
-preset ultrafast ^
-tune zerolatency ^
-thread_type slice ^
-slices 1 ^
-intra-refresh 1 ^
-r 30 ^
-g 60 ^
-s 800x600 ^
-aspect 4:3 ^
-acodec aac ^
-ar 44100 ^
-b:v 2.5M ^
-minrate:v 900k ^
-maxrate:v 2.5M ^
-bufsize:v 5M ^
-b:a 128K ^
-pix_fmt yuv420p ^
-f mpegts udp://192.168.0.123:35001?pkt_size=1316
```
Test with VLC
```
udp://@192.168.0.123:35001
```

