


```shell
$ ffmpeg -loglevel error -f v4l2 -i /dev/video0 -f mpegts udp://localhost:1111
```

```shell
$ ffplay udp://localhost:1111
```