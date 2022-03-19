<details>
<summary><b>Table of Contents :point_left:</b></summary>
<!-- MarkdownTOC -->

1. [x] [Install Gstreamer](#install-gstreamer)
1. [x] [Using Gstreamer](#using-gstreamer)
   1. [x] [Capture from Webcam](#Capture-from-webcam)
   1. [x] [Capture from Webcam every 10 second](#Capture-from-Webcam-every-10-second)
1. [x] [Live streaming](#live-streaming)
   1. [x] [UDP Streaming](#udp-streaming)
   1. [x] [TCP Streaming](#tcp-streaming)
   1. [ ] [RTSP Streaming ERROR Updating](#RTSP-Streaming-ERROR-Updating)
1. [x] [Generate a Gstreamer pipeline diagram](#generate-a-gstreamer-pipeline-diagram)
</details>

```shell
### X264 encode/decode
$ gst-launch-1.0 -e v4l2src device=/dev/video3 ! video/x-raw, framerate=15/1 ! videoconvert ! x264enc pass=pass1 quantizer=20 tune=zerolatency ! video/x-h264 ! rtph264pay pt=50 ! udpsink host=192.168.68.38 port=5000 sync=false

$ gst-launch-1.0 -v udpsrc port=5000 ! application/x-rtp, payload=96, encoding-name=H264, clock-rate=9000 ! rtph264depay ! h264parse ! avdec_h264 ! videoconvert ! autovideosink/(ximagesink)
``` 

```shell
### X264 encode/decode ===========> Export File
$ gst-launch-1.0 -e v4l2src device=/dev/video3 ! video/x-raw, framerate=15/1 ! videoconvert ! x264enc pass=pass1 quantizer=20 tune=zerolatency ! video/x-h264 ! rtph264pay pt=50 ! udpsink host=192.168.68.38 port=5200

$ gst-launch-1.0 -v udpsrc port=5200 ! application/x-rtp, payload=96, encoding-name=H264, clock-rate=9000  ! rtph264depay ! h264parse ! avdec_h264 ! videoconvert ! video/x-raw,format=RGB ! videorate ! video/x-raw,framerate=2/1 ! jpegenc ! multifilesink location=/home/dieptran/Pictures/Dot2/test%03d.jpg
``` 

Install Gstreamer
================= 
## <Master(Receiver Side): Server Desktop – Slave(Sender Side): Jetson Nano> 
* Camera: webcam Logitech C310  
* Server Desktop: Ubuntu 18.04 
* Jetson Nano: jetpack 46 

[1st Step](#1stStep): Check gstreamer packages. 

When you scan your system for GStreamer, you will find several packages of version 1.18.5. (if you using ubuntu 18.04) already installed.
```shell
$ dpkg -l | grep gstreamer
``` 
![Screenshot from 2022-03-02 13-52-45](https://user-images.githubusercontent.com/69444682/156381263-07db38fb-2cff-44ab-bd5b-16dc6efa6499.png)


There are a few addition plugins you must install before you can stream live video. Please, follow the commands below. 
```shell
$ sudo apt-get install libx264-dev libjpeg-dev 
```

[2nd Step](#2ndStep): Install other gstreamer packages from Ubuntu Software or use install commands below: 
```shell
$ sudo apt-get install libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev libgstreamer-plugins-bad1.0-dev gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly gstreamer1.0-libav gstreamer1.0-doc gstreamer1.0-tools gstreamer1.0-x gstreamer1.0-alsa gstreamer1.0-gl gstreamer1.0-gtk3 gstreamer1.0-qt5 gstreamer1.0-pulseaudio 
```

Check Ubuntu Software
---------------------
![Screenshot from 2022-03-02 20-32-22](https://user-images.githubusercontent.com/69444682/156381275-57978e89-512d-4d7f-9f3f-e5954f5ae9e1.png)
![Screenshot from 2022-03-02 20-32-27](https://user-images.githubusercontent.com/69444682/156381310-0973ec98-dd45-4e2c-95d8-ffc43c9d2c19.png)
[3rd Step](#3rdStep): If you build gst-rtsp-server from source , please let follow commands below:   
```shell
$ sudo apt-get install gtk-doc-tools 
$ wget https://gstreamer.freedesktop.org/src/gst-rtsp-server/gst-rtsp-server-1.14.5.tar.xz 
$ tar -xf gst-rtsp-server-1.14.5.tar.xz 
$ cd gst-rtsp-server-1.14.5 
$ ./configure 
$ make 
$ sudo make install 
$ sudo ldconfig 
```