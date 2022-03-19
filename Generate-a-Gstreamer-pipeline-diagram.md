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
