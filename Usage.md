If you're interested in learning how to use PUBGIS, this is the right place.

When PUBGIS is started, you'll see this screen (without the numbers):

![main screen](https://raw.githubusercontent.com/andrewzwicky/PUBGIS/master/docs/usage.png)

If you click the **Live** tab (2), you'll see this screen:

![live tab](https://raw.githubusercontent.com/andrewzwicky/PUBGIS/master/docs/usage_live.png)

In this screenshot, the selectable items are highlighted and will be explained one-by-one below.

## Input

1.  **Video**  input.

2. **Live**  input.

In order for PUBGIS to analyze the gameplay, you must either supply a video file, or start PUBIS recording as you play.  These tabs control which input will be used.  Select either Video or Live, then processed to input any additional information you need.

## Video Input Parameters

If you selected Video:

3. **Video file**:  The path to the video file on your computer.  You can browse to the file, or drag it right into PUBGIS.

4. **Landing Time**:  The time in the video where you land your initial parachute.  This is most useful if there are several games in one video.

5. **Output File**:  The final output image file.  This will be auto-populated, but you can change it if you like.

6. **Death Time**:  The time in the video where you died.  This is useful if you were playing a squads game and spectated your teammates after you died.  If the video continues to analyze this section, it may provide incorrect information.

## Display Parameters

7. **Path Color**: You can change the path color and transparency here.

8. **Path Thickness**: This changes the thickness of the output path.

9. **Time Step**:  This changes how frequently the position is updated.  A faster update means more detail in the path, but processing will take more time.

## Start/Stop

10. **Process**:  Pressing Process will begin analyzing the game.

11. **Stop**:  Stop will stop the processing and output the path that has been analyzed so far.

## Output Parameters

12.  **Disable Preview**:  Disabling the preview saves a small amount of CPU loading, most obvious during live recordings.

13. **Output JSON**:  If selected, an additional JSON file with coordinates will be created.  Only used for debugging at this time.

14. **Output Full Map**:  If selected, the output image file will not be cropped, and will be the full size map.

## Live Input Parameters

15. **Monitor**: Select the monitor which you'll be playing on

16. **Output Directory**:  This is the directory where output files will be placed.  They will be automatically named.
