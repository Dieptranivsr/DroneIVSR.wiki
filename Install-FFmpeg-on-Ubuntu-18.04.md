`FFmpeg` is a free and open-source command-line tool for transcoding multimedia files. It contains a set of shared audio and video libraries such as `libavcodec`, `libavformat`, and `libavutil`. With `FFmpeg`, you can convert between various video and audio formats, set sample rates, and resize videos.

This tutorial covers the steps required to install `FFmpeg` on `Ubuntu 18.04`. We will show you how to install the distro stable version and the latest version of `FFmpeg`.

Installing FFmpeg 3.x on Ubuntu
-------------------------------

1.Start by updating the packages list:
```shell
sudo apt update
```
Next, install FFmpeg by typing the following command:
```shell
sudo apt install ffmpeg

To validate that the package is installed properly use the ffmpeg -version command which prints the FFmpeg version:
```shell
ffmpeg -version
```
The output should look something like this:
```shell
ffmpeg version 3.4.4-0ubuntu0.18.04.1 Copyright (c) 2000-2018 the FFmpeg developers
built with gcc 7 (Ubuntu 7.3.0-16ubuntu3)Copy
```
To print all available FFmpeg’s encoders and decoders type:
```shell
ffmpeg -encoders
ffmpeg -decoders
```