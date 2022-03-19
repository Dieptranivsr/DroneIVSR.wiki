`FFmpeg` is a free and open-source command-line tool for transcoding multimedia files. It contains a set of shared audio and video libraries such as `libavcodec`, `libavformat`, and `libavutil`. With `FFmpeg`, you can convert between various video and audio formats, set sample rates, and resize videos.

This tutorial covers the steps required to install `FFmpeg` on `Ubuntu 18.04`. We will show you how to install the distro stable version and the latest version of `FFmpeg`.

Installing FFmpeg 3.x on Ubuntu
-------------------------------

1. Start by updating the packages list:
```shell
sudo apt update
```
2. Next, install FFmpeg by typing the following command:
```shell
sudo apt install ffmpeg
```
3. To validate that the package is installed properly use the ffmpeg -version command which prints the FFmpeg version:
```shell
ffmpeg -version
```
The output should look something like this:
```shell
ffmpeg version 3.4.8-0ubuntu0.2 Copyright (c) 2000-2020 the FFmpeg developers
built with gcc 7 (Ubuntu 7.5.0-3ubuntu1~18.04)
configuration: --prefix=/usr --extra-version=0ubuntu0.2 --toolchain=hardened --libdir=/usr/lib/x86_64-linux-gnu --incdir=/usr/include/x86_64-linux-gnu --enable-gpl --disable-stripping --enable-avresample --enable-avisynth --enable-gnutls --enable-ladspa --enable-libass --enable-libbluray --enable-libbs2b --enable-libcaca --enable-libcdio --enable-libflite --enable-libfontconfig --enable-libfreetype --enable-libfribidi --enable-libgme --enable-libgsm --enable-libmp3lame --enable-libmysofa --enable-libopenjpeg --enable-libopenmpt --enable-libopus --enable-libpulse --enable-librubberband --enable-librsvg --enable-libshine --enable-libsnappy --enable-libsoxr --enable-libspeex --enable-libssh --enable-libtheora --enable-libtwolame --enable-libvorbis --enable-libvpx --enable-libwavpack --enable-libwebp --enable-libx265 --enable-libxml2 --enable-libxvid --enable-libzmq --enable-libzvbi --enable-omx --enable-openal --enable-opengl --enable-sdl2 --enable-libdc1394 --enable-libdrm --enable-libiec61883 --enable-chromaprint --enable-frei0r --enable-libopencv --enable-libx264 --enable-shared
libavutil      55. 78.100 / 55. 78.100
libavcodec     57.107.100 / 57.107.100
libavformat    57. 83.100 / 57. 83.100
libavdevice    57. 10.100 / 57. 10.100
libavfilter     6.107.100 /  6.107.100
libavresample   3.  7.  0 /  3.  7.  0
libswscale      4.  8.100 /  4.  8.100
libswresample   2.  9.100 /  2.  9.100
libpostproc    54.  7.100 / 54.  7.100
```
To print all available FFmpeg’s encoders and decoders type:
```shell
ffmpeg -encoders
ffmpeg -decoders
```
That’s it. FFmpeg 3 is now installed on your system, and you can start using it.

Installing FFmpeg 4.x on Ubuntu
-------------------------------
The FFmpeg version 4.x adds a number of new filters, encoders, and decoders.

The easiest way is to install FFmpeg 4.x on Ubuntu 18.04 is by using the snappy packaging system.

Open your terminal by pressing Ctrl+Alt+T and install the FFmpeg snap package, by typing:
```shell
sudo snap install ffmpeg
```
