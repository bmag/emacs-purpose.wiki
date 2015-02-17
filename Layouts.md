Purpose lets you save and load the window layout of frames in a simple way.

### Changing window layout
To add, remove or resize windows, use regular Emacs commands (`split-window-below`, `enlarge-window`, etc.).

### Saving and loading window layouts
When Purpose save a window layout, it saves the position, size, purpose and purpose-dedication state of each window.
- `purpose-save-window-layout`: save to file the window layout of the current frame
- `purpose-load-window-layout`: load from file a window layout and make it the layout of the current frame
- `purpose-save-frame-layout`: save to file the window layouts of all frames
- `purpose-load-frame-layout`: delete all frames, load a list of window layouts from file and make new frames accordingly

### Resetting window layout
Purpose lets you reset the window layout to the previous layout you loaded.
- `purpose-reset-window-layout`: reload the latest window layout you used
- `purpose-reset-frame-layout`: reload the latest frame layout you used