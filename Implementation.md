PUBGIS does several things to try to most accurately find the player's position on the minimap.

First, we must determine whether the minimap is actually even being displayed on the screen.  There are many cases where other information is on the screen and the minimap is no longer visible.  The biggest examples of this are the inventory screen and the full-screen map.

To make this determination, 

PUBGIS first determines whether the minimap is actually being displayed in the correct position by checking for the player indicator.  Currently, this is done by masking everything except the area where the indicator should be, then checking the mean color.  If this mean color is within the acceptable range (basically white/light gray), then it's assumed that the minimap is up.

 PUBGIS then uses template matching to attempt to match the minimap with the correct section on the full map.  This technique "slides" the template image across the full image, comparing the matches at each point.  The best match that above the acceptability threshold is selected, and the coordinates are calculated from the location.

<p align="center">
  <img src="https://raw.githubusercontent.com/andrewzwicky/PUBGIS/master/docs/example_minimap.jpg" width="45%">
  <img src="https://raw.githubusercontent.com/andrewzwicky/PUBGIS/master/docs/example_minimap_location.jpg" width="45%">
</p>

### Limitations

PUBGIS has some shortcomings right now:
* PUBGIS relies on viewing the minimap frequently, so if you have the full map open for extended time (i.e. passenger in a vehicle), PUBGIS may not be able to find your position during that time.