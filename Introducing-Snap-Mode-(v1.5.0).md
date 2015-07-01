With the latest version (1.5.0), we introduced a new default behaviour for the landmarker as well as a series of improvements to the interface for selecting and handling groups of landmarks.

## Snap mode

The landmarker is now by default in the new *snap* mode which will select the landmark closest to the mouse and display visual guides to help locate the target.

The currently selected landmark is highlighted in pink and in green in the left sidebar. This selection changes as you move the mouse, in order to lock the current selected landmark, hold the ctrl key while moving your mouse: the landmark closest to the mouse will be maintained as long as you keep the key down.

Once a landmark is selected this way (left) clicking anywhere will move it to the specified location, this also applies to clicking on the landmark which will nudge it (instead of deselecting as before).

Clicking on a landmark and dragging it still works as expected.

This mode can be disabled by hitting the *e* key or using the switch in the options panel (bottom right). The alternative is similar to how the tool worked before this version by disabling auto-selection and targeting help.

## Inserting new landmarks

**Insertion is now strictly a right click action** which will insert the next unset landmark at the specified location. The next landmark is marked by a white underline in the left sidebar. If there is none, it will be the first unset landmark from the top.

You can change the next inserted landmark by clicking on an unset landmark in the left sidebar, we have improved the logic so after insertion the next unset landmark will be ready for insertion (rather the going back to the first unset landmark from the top as before).

## Group editing

In addition to selecting a group by holding shift + dragging the mouse, we have added 3 ways to select a set of landmarks:

+ Double click on landmark in the left sidebar will select the entire group this landmark belongs to (the line)
+ shift + click in the left sidebar will select all landmarks
+ As long as one landmark is selected (this includes the closest to the mouse as introduced by snap mode), you can hit *g* to complete the group(s), this will select all landmarks in groups which already have selected landmarks

ctrl/cmd + click on a landmark will also start a group selection.

Once a set of landmarks has been selected you can drag from any of them to translate them, as well as use the arrow keys on your keyboard to translate them. You can get out of the group selection by hitting *escape*, *q* or left clicking anywhere that is not a landmark.
