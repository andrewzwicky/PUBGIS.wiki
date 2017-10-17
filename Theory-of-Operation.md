# Overview

This document outlines the approach that PUBGIS uses to determine the players location as accurately as possible.  It assumes a basic level of familiarity with PUBG and what PUBGIS is trying to accomplish.

The first component of the matching is the `full_map`.  This is the unmodified, full-scale map that PUBG uses.  It is stored at `PUBGIS/pubgis/images/full_map.jpg`.  `unscaled` positions are (x,y) coordinates on this map.

At a high level, PUBGIS uses a technique called [Template Matching](http://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_imgproc/py_template_matching/py_template_matching.html) to compare the player's minimap at any given time to the reference map.

In practice, PUBGIS makes many adjustments and corrections to ensure accuracy and also to account for multiple resolution support. 

## Procedure
Our goal is to get a series of `unscaled` player positions from a series of minimaps.  These minimaps are supplied every `time_step` seconds.  What steps do we need to take to make this happen?

## Map Preparation
First, it's important to note that because PUBGIS accepts input from many different resolutions, the input minimap may be differently sized.  For example, the minimap size from `1920x1080` input is `252` pixels and the minimap from `2560x1440` input is `335` pixels. (see [SUPPORTED_RESOLUTIONS](https://github.com/andrewzwicky/PUBGIS/blob/master/pubgis/minimap_iterators/generic.py#L1)).  For all resolutions, the minimap represents a scaled down version of the `full_map`.  This means if we tried to overlay a minimap on the full map, we'd get something like this:

![Map Scaling](https://raw.githubusercontent.com/andrewzwicky/PUBGIS/master/docs/theory_of_operation/scaling_example.jpg)


To address this, the `full_map` is scaled based on the input minimap size to make a `scaled_map`.

For the template matching, we want the images to be grayscale as well.  To be honest, I'm not sure exactly why the images should be grayscale, but my best guess is that it eliminates color variances and speeds up the comparison of the two images.  In any case, we need our `scaled_map` to be grayscale as well.

## Template Matching
The template matching itself provides an array of correlations showing where the most likely match for our minimap is.  This looks something like this:

![Template Match Result](https://raw.githubusercontent.com/andrewzwicky/PUBGIS/master/docs/theory_of_operation/template_match_example.jpg)

The bright area highlighted in red shows the likeliest match for our minimap.  To get the likeliest area, simply find the minimum value in the array, and that will give you the coordinates for the match.  The correlation of the match will be stored as `template_match_result`.

## Match Validation
Template matching will always return a result, so it's important that we filter out potential bad matches.  This match validation is done by comparing two measures to a set of thresholds.

### 1. Color Difference
To determine if the supplied area of the screen is even a minimap, we take the difference of the color that should be occupied by the player indicator in the minimap, and the color of the area around it.  This is stored as `color_diff`.
For example:

![Successful Match](https://raw.githubusercontent.com/andrewzwicky/PUBGIS/master/docs/theory_of_operation/color_diff_good_example.jpg)

![Unsuccessful Match](https://raw.githubusercontent.com/andrewzwicky/PUBGIS/master/docs/theory_of_operation/color_diff_bad_example.jpg)

### 2. Template Match Correlation
From our template match, we received a correlation, telling us how close of a fit our potential match is.

Using this information, compare both the `color_diff` and `template_match_result` against a set of thresholds.  In summary, the more closely correlated the match is, the larger color difference is acceptable.  

For example, if someone has their inventory open and the minimap looks like this:

![Inventory](https://raw.githubusercontent.com/andrewzwicky/PUBGIS/master/tests/bad/2017-09-07_22-13-14_69.jpg)

That's likely to be both a low `color_diff` and low `template_match_result`.

***

However, if they have the full-screen map open, we might see something like this:

![Full Map](https://raw.githubusercontent.com/andrewzwicky/PUBGIS/master/tests/bad/gamescom_squads_g1_tsm_aimpr_42300.jpg)

Which may fit the map well (high `template_match_result`), but has low `color_diff`, so can be thrown out.

We're trying to filter out invalid minimaps by ensuring the player icon is present, and it can be matched reasonably well to a position on the minimap.

## Unscaled Position
Now that the `scaled_position` has been found, that will be unscaled to properly identify the position on the `full_map`.

### First Match
Just because our `unscaled_position` was returned valid doesn't mean that we can actually use it.  Because of the repetition in the water tiles, it's likely that if the first match is done over water, it will be in the incorrect location.  There are many places in the water that present identical minimaps.  Without prior context of where the player came from, these can't be differentiated.

Because of this, there is a land_mask that `unscaled_positions` are compared against:

![Land Mask](https://raw.githubusercontent.com/andrewzwicky/PUBGIS/master/pubgis/images/land_mask.jpg)

If this is the first found match, it must be on land for it to be processed properly.  Once the first land match has been found, subsequent matches can be made on land.

**Congratulations**, we've matched 1 minimap to an `unscaled_position` on the `full_map`.  This is done each `time_step` to create a series of positions.

## Next Matches
If am `unscaled_position` was successfully found, the next search for the position can be adjusted to speed up processing and improve accuracy.

### Context
For the first match, the entire map must be send to the template matching algorithm because the player could be anywhere on the entire map.  Once a match is found however, we can limit the area that the template matching must be done over.

Because the player can only travel so fast, there is maximum distance that the player can travel between time steps of processing.  Using this information, a `context` is calculated that is used to make a smaller area of the grayscale map. 

However, if a position is missed (i.e. player has their inventory open, etc.), then this `context` must be expanded because the player could have moved during both of the missed frames.  The `context` continues to expand until a new match is made again.  The `context` speed of expansion is also dependent on the `time_step` because that dictates the distance that can be traveled between frames.