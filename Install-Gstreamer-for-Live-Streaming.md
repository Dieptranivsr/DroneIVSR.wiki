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
Generate a Gstreamer pipeline diagram
=====================================

1. Install Dot
```shell
$ sudo apt-get install graphviz
```
2. In the target, run:
```shell
$ export GST_DEBUG_DUMP_DOT_DIR=/tmp/
```
This will place the .dot generated files in your /tmp/ directory, you can change that directory if you need to.

3. Run your pipeline, for example:
```shell
$ gst-launch-1.0 audiotestsrc num-buffers=1000 ! fakesink sync=false
```
After the pipeline is over, you can see the .dot generated files, and the "*PLAYING_PAUSED*" one is typically used to generate the diagram.
```shell
$ ls /tmp
0.00.00.972540004-gst-launch.NULL_READY.dot
0.00.01.051387461-gst-launch.READY_PAUSED.dot
0.00.01.074729712-gst-launch.PAUSED_PLAYING.dot
0.00.12.187852589-gst-launch.PLAYING_PAUSED.dot
0.00.12.201485839-gst-launch.PAUSED_READY.dot
 etc ...
```
4. In your host machine, generate the diagram from the dot file

This step implies that you know how to transfer the .dot file from your target to your host machine. Once you've done that, you can generate the .png image using the "dot" command in your host:
```shell
$ dot -Tpng 0.00.24.846778049-gst-launch.PLAYING_PAUSED.dot > pipeline.png
```
5. Open up your image

Once the image has been created, you can open it with your favorite image viewer, for example:
```shell
$ eog pipeline.png
```
Example: [Capture from webcam every 10 second](#Capture-from-Webcam-every-10-second)
![pipeline2](https://user-images.githubusercontent.com/69444682/156893918-9566a357-d5a5-42f9-accc-3af6234ffe39.png)

GstShark
========
`GstShark` is an open-source project from RidgeRun that provides benchmarks and profiling tools for GStreamer 1.7.1 (and above). It includes tracers for generating debug information plus some tools to analyze the debug information. GstShark provides easy to use and useful tracers, paired with analysis tools to enable straightforward optimizations.

GstShark leverages GStreamer's tracing hooks and open-source and standard tracing and plotting tools to simplify the process of understanding the bottlenecks in your pipeline.
* vimeo version (may have better lipsync)
* embedvideo (below)

Features
--------
`GstShark` is a set of data acquisition tools that yield some intermediate results and some data analysis tools that process those results.

Tracers
-------

`GstShark` currently includes nine different tracers. They are described in detail in the tracers section later in this documentation.

| Tracer | Description |
| --- | --- |
| `InterLatency` | build and run GStreamer pipelines from the command line |
| `ProcTime` | find out what GStreamer elements you have available and their capabilities |
| `Framerate` |  discover the internal structure of media files |
| `Schedule Time` |  discover the internal structure of media files |
| `CPU Usage` |  discover the internal structure of media files |
| `Graphic` |  discover the internal structure of media files |
| `Bitrate` | Records a graphical representation of the current pipeline. |
| `Queue Level` | Measures the amount of data queued in every queue element in the pipeline. |
| `Buffer` | Prints information of every buffer that passes through every sink pad in the pipeline. This information contains PTS and DTS, duration, size, flags and even refcount. |
