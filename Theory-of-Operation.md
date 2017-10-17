# Overview

This document outlines the approach that PUBGIS uses to determine the players location as accurately as possible.

The first component of the matching is the `full_map`.  This is the unmodified, full-scale map that PUBG uses.  It is stored at `PUBGIS/pubgis/images/full_map.jpg`.  `unscaled` positions are (x,y) coordinates on this map.

At a high level, PUBGIS uses a technique called [Template Matching](http://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_imgproc/py_template_matching/py_template_matching.html) to compare the player's minimap at any given time to the reference map.

In practice, PUBGIS makes many adjustments and corrections to ensure accuracy and also to account for multiple resolution support. 

## Procedure
Our goal is to get a series of `unscaled` player positions.  What steps do we need to take to make this happen?

### Map Scaling
First, it's important to note that because PUBGIS accepts input from many different resolutions, the input minimap may be differently sized.  For example, the minimap size from `1920x1080` input is `252` pixels and the minimap from `2560x1440` input is `335` pixels. ([SUPPORTED_RESOLUTIONS] https://github.com/andrewzwicky/PUBGIS/blob/master/pubgis/minimap_iterators/generic.py#L1)).  For all resolutions, the minimap represents a scaled down version of the `full_map`.  This means if we tried to overlay a minimap on the 