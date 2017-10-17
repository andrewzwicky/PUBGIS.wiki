This page talks about using PUBGIS as a python library rather than through the GUI.

### Simple Example
It's easiest to start with a simple example, (substituting `VIDEO_PATH` with a path to a video on your PC):

```python
from pubgis.minimap_iterators.video import VideoIterator
from pubgis.match import PUBGISMatch

video = VideoIterator(r"VIDEO_PATH")
match = PUBGISMatch(video)

for percent, time_stamp, full_position in match.process_match():
    print(percent, time_stamp, full_position)
```

This example takes an input video file, processes it using PUBGIS, and prints the output information as it is processed.

`full_position` is the most useful piece of information, corresponding to coordinates on the full, unscaled PUBG map ([https://github.com/andrewzwicky/PUBGIS/blob/master/pubgis/images/full_map.jpg](https://github.com/andrewzwicky/PUBGIS/blob/master/pubgis/images/full_map.jpg)).