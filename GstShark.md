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

Installing GstShark Tracers
---------------------------
GstShark is an open-source source project by Ridgerun Engineering. It is publicly available [here](https://github.com/RidgeRun/gst-shark).

You can download the source using git:
```
$ git clone https://github.com/RidgeRun/gst-shark.git
```
Install Graphviz, octave, epstool and babeltrace
```
$ sudo apt install graphviz libgraphviz-dev
$ sudo apt install octave epstool babeltrace
```



