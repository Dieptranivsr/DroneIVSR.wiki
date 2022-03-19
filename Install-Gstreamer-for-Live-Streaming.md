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
# Using Gstreamer
## Note
| Command | Description |
| --- | --- |
| `gst-launch-1.0` | build and run GStreamer pipelines from the command line |
| `gst-inspect-1.0` | find out what GStreamer elements you have available and their capabilities |
| `gst-discoverer-1.0` |  discover the internal structure of media files |

Live Streaming
==============
## Check video quality from webcam
You can see cameras attached to your Jetson Nano with the command:
```
Note for this cases: autovideosink ~= xvimagesink
```
```shell
$ gst-device-monitor-1.0              # Camera Logitech C310
```
![Screenshot from 2022-02-28 18-33-12](https://user-images.githubusercontent.com/69444682/156383528-00f42348-42af-47b8-9b47-e38ee7f9da06.png)

```shell
$ gst-device-monitor-1.0              # Depth Camera D435
```
![Screenshot from 2022-03-11 17-36-09](https://user-images.githubusercontent.com/69444682/158006784-9eaf98e7-1400-430e-8038-e50861c159c5.png)
![Screenshot from 2022-03-11 17-36-16](https://user-images.githubusercontent.com/69444682/158006787-26720612-dcd4-4a72-bffc-d3f1cff6efb6.png)

## Show Video - You can dowload from [link](https://www.elecard.com/storage/video/Elecard_about_Tomsk_part2_HEVC_UHD.mp4)
```shell
$ gst-launch-1.0 filesrc location=./Elecard_about_Tomsk_part2_HEVC_UHD.mp4 ! qtdemux ! queue ! avdec_h265 ! videoconvert ! videoscale ! video/x-raw, width=1980, height=1280 ! xvimagesink
```
![Video about Tomsk part 2](https://user-images.githubusercontent.com/69444682/156391332-ad5fbaea-34bb-47d8-98c0-b832e0b6bc7a.jpg)

Show Video from Webcam
----------------------
```shell
$ gst-launch-1.0 v4l2src device=/dev/video0 ! videoconvert! videoscale ! video/x-raw, width=1280, height=720 ! timeoverlay halignment=left valignment=bottom text="Time:" shaded-background=true font-desc="Sans, 12" ! clockoverlay halignment=right valignment=bottom shaded-background=true time-format="CLOCK: %D %H:%M:%S" font-desc="Sans, 12" ! autovideosink
```
![Screenshot from 2022-03-02 22-39-37](https://user-images.githubusercontent.com/69444682/156395226-871885a5-8391-45ae-adbf-e0b66e39b318.png)
Capture from Webcam
-------------------
```shell
$ gst-launch-1.0 v4l2src num-buffers=1 ! jpegenc ! filesink location=capture1.jpeg
```
Capture from Webcam every 10 second
-----------------------------------
| Element  | Description |
| ------------- | ------------- |
| `videoconvert` | does raw video format conversion, making sure other elements can understand each other.  
| `decodebin` | automatically constructs a decoding pipeline using available decoders and demuxers via auto-plugging until raw media is obtained. It is used internally by 'uridecodebin' which is often more convenient to use, as it creates a suitable source element as well. It replaces the old 'decodebin' element. It acts like a demuxer, so it offers as many source pads as streams are found in the media.|
```shell
* Because the output image captured from the webcam is video/x-raw and image/jpeg format.
* So you must use extra element( decodebin && videoconvert) to get png images. 

* jpeg format
gst-launch-1.0 -v v4l2src device=/dev/video0 ! videorate ! video/x-raw,framerate=1/10 ! jpegenc ! multifilesink location=file-%02d.jpg
* png format
gst-launch-1.0 -v v4l2src device=/dev/video0 ! videorate ! video/x-raw,framerate=1/10 ! decodebin ! videoconvert ! pngenc  ! multifilesink location=file-%02d.png
```
![Screenshot from 2022-03-03 23-06-07](https://user-images.githubusercontent.com/69444682/156873099-86a6f97a-c61a-4d02-bd91-87443f663e89.png)

Live streaming
==============
UDP Streaming
-------------
```shell
# get the IP address of receiver side
$ hostname -I

# start the sender (Jetson Nano)
$ gst-launch-1.0 -v v4l2src device=/dev/video0 num-buffers=-1 ! video/x-raw, width=640, height=480, framerate=30/1 ! videoconvert ! jpegenc ! rtpjpegpay ! udpsink host=192.168.68.38 port=5200

# start the reciever (Laptop/Desktop)
$ gst-launch-1.0 -v udpsrc port=5200 ! application/x-rtp, media=video, clock-rate=90000, payload=96 ! rtpjpegdepay ! jpegdec ! videoconvert ! autovideosink
```
TCP Streaming
-------------
```shell
# get the IP address of sender side
$ hostname -I

# start the sender (Jetson Nano)
$ gst-launch-1.0 -v v4l2src device=/dev/video0 num-buffers=-1 ! video/x-raw,width=640,height=480, framerate=30/1 ! videoconvert ! jpegenc ! tcpserversink  host=192.168.68.66 port=5000

# start the reciever (Laptop/Desktop)
$ gst-launch-1.0 tcpclientsrc host=192.168.68.66 port=5000 ! jpegdec ! videoconvert ! autovideosink
```
RTSP Streaming ERROR Updating
-------------------------------------
```shell
# get the IP address of sender side
$ hostname -I

cd ~/gst-rtsp-server-1.14.5/examples
# start the sender (Jetson Nano)
$ ./test-launch "v4l2src device=/dev/video0 ! video/x-h264, width=640, height=480, framerate=30/1 ! h264parse config-interval=1 ! rtph264pay name=pay0 pt=96"

# start the reciever (Laptop/Desktop)
$ gst-launch-1.0 rtspsrc location=rtsp://192.168.68.66:8554/test/ latency=10 ! decodebin ! autovideosink
```

Send image through UDP Streaming and Save file (10 second/frame)
----------------------------------------------------------------
```shell
# start the sender (Jetson Nano)
gst-launch-1.0 -v v4l2src device=/dev/video0 ! video/x-raw, framerate=5/1 ! videoconvert ! jpegenc ! rtpjpegpay ! udpsink host=192.168.68.17 port=5200

# Check time on sender side
gst-launch-1.0 -v v4l2src device=/dev/video0 ! video/x-raw, framerate=5/1 ! videoconvert ! jpegenc ! rtpjpegpay ! udpsink host=192.168.68.17 port=5200

# start the reciever (Laptop/Desktop)
gst-launch-1.0 -v udpsrc port=5200 ! application/x-rtp, payload=96, encoding-name=JPEG ! rtpjpegdepay ! videorate ! image/jpeg, framerate=1/5 ! decodebin ! videoconvert ! pngenc ! multifilesink location=/media/data/team_ROS/tien/files/automatic_reconstruction/images/file-%03d.png
```
Pipeline on sender side
![pipelinex](https://user-images.githubusercontent.com/69444682/157583968-dfa76f30-4cf5-42f9-833f-a2466ba2228d.png)

Pipeline on receiver side
![pipeline7n](https://user-images.githubusercontent.com/69444682/157583982-e441eca2-5059-4f78-8983-d8f98b69d993.png)


Jetson With Camera D435
-----------------------
```shell
# start the sender (Jetson Nano)
gst-launch-1.0 -v v4l2src device=/dev/video2 ! video/x-raw, framerate=6/1 ! videoconvert ! jpegenc ! rtpjpegpay ! udpsink host=192.168.68.17 port=5200

# start the reciever (Laptop/Desktop)
gst-launch-1.0 -v udpsrc port=5200 ! application/x-rtp, payload=96, encoding-name=JPEG ! rtpjpegdepay ! videorate ! image/jpeg, framerate=1/3 ! decodebin ! videoconvert ! pngenc ! multifilesink location=/media/data/team_ROS/tien/files/automatic_reconstruction/images/file-%03d.png
```
| Element | Description |
| --- | --- |
| `v4l2src` | can be used to capture video from v4l2 devices, like webcams and tv cards |
| `videorate` | This element takes an incoming stream of timestamped video frames. It will produce a perfect stream that matches the source pad's framerate. <br/> The correction is performed by dropping and duplicating frames, no fancy algorithm is used to interpolate frames (yet). <br/> By default the element will simply negotiate the same framerate on its source and sink pad. |
| `capsfilter` |  The element does not modify data as such, but can enforce limitations on the data format. |
| `videoconvert` | Convert video frames between a great variety of video formats |
| `jpegenc` | Encodes jpeg images |
| `rtpjpegpay` |  Payload encode JPEG pictures into RTP packets according to RFC 2435. For detailed information see: http://www.rfc-editor.org/rfc/rfc2435.txt <br/> The payloader takes a JPEG picture, scans the header for quantization tables (if needed) and constructs the RTP packet header followed by the actual JPEG entropy scan. <br/> The payloader assumes that correct width and height is found in the caps. |
| `udpsink` | udpsink is a network sink that sends UDP packets to the network. It can be combined with RTP payloaders to implement RTP streaming. |
| `udpsrc` | udpsrc is a network source that reads UDP packets from the network. It can be combined with RTP depayloaders to implement RTP streaming. <br/> The udpsrc element supports automatic port allocation by setting the property to 0. After setting the udpsrc to PAUSED, the allocated port can be obtained by reading the port property. <br/> udpsrc can read from multicast groups by setting the property to the IP address of the multicast group. <br/> Alternatively one can provide a custom socket to udpsrc with the property, udpsrc will then not allocate a socket itself but use the provided one. <br/> The property is mainly used to give a type to the UDP packet so that they can be autoplugged in GStreamer pipelines. This is very useful for RTP implementations where the contents of the UDP packets is transferred out-of-bounds using SDP or other means. <br/> The property is used to change the default kernel buffersizes used for receiving packets. The buffer size may be increased for high-volume connections, or may be decreased to limit the possible backlog of incoming data. The system places an absolute limit on these values, on Linux, for example, the default buffer size is typically 50K and can be increased to maximally 100K. <br/> The property is used to strip off an arbitrary number of bytes from the start of the raw udp packet and can be used to strip off proprietary header, for example. 
| `rtpjpegdepay` | Extracts JPEG video from RTP packets (RFC 2435) |
| `multifilesink` | Write incoming data to a series of sequentially-named files. <br/> This element is usually used with data where each buffer is an independent unit of data in its own right (e.g. raw video buffers or encoded JPEG or PNG images) or with streamable container formats such as MPEG-TS or MPEG-PS. <br/> It is not possible to use this element to create independently playable mp4 files, use the splitmuxsink element for that instead. <br/> The filename property should contain a string with a %d placeholder that will be substituted with the index for each filename. <br/> If the property is TRUE, it sends an application message named GstMultiFileSink after writing each buffer. |

Send image from D435
--------------------
```shell
# Depth camera D435
# JPG image
# start the sender (Jetson Nano)
gst-launch-1.0 -v v4l2src device=/dev/video2 ! video/x-raw, framerate=6/1 ! videoconvert ! jpegenc ! rtpjpegpay ! udpsink host=192.168.68.17 port=5200

# start the reciever (Laptop/Desktop)
gst-launch-1.0 -v udpsrc port=5200 ! application/x-rtp, payload=26, encoding-name=JPEG ! rtpjpegdepay ! videorate ! image/jpeg, framerate=1/5 ! multifilesink location=/media/data/team_ROS/tien/files/automatic_reconstruction/images/file-%03d.jpg

# PNG image
# start the sender (Jetson Nano)
gst-launch-1.0 -v v4l2src device=/dev/video2 ! video/x-raw, framerate=6/1 ! videoconvert ! jpegenc ! rtpjpegpay ! udpsink host=192.168.68.17 port=5200

# start the reciever (Laptop/Desktop)
gst-launch-1.0 -v udpsrc port=5200 ! application/x-rtp, payload=26, encoding-name=JPEG ! rtpjpegdepay ! videorate ! image/jpeg, framerate=1/5 ! decodebin ! videoconvert ! pngenc ! multifilesink location=/media/data/team_ROS/tien/files/automatic_reconstruction/images/file-%03d.png
```
![receiversas](https://user-images.githubusercontent.com/69444682/158322094-c285d068-e760-40d2-a738-6c1316c9eb01.png)
![senderss](https://user-images.githubusercontent.com/69444682/158322100-3d527780-081b-4a2e-8f70-967e0e01a3ad.png)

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
