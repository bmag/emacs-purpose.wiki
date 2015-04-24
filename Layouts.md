<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc/generate-toc again -->
**Table of Contents**

- [Changing window layout](#changing-window-layout)
- [Saving and loading window layouts](#saving-and-loading-window-layouts)
- [Resetting window layout](#resetting-window-layout)

<!-- markdown-toc end -->

Purpose lets you save and load the window layout of frames in a simple way.

# Changing window layout
To add, remove or resize windows, use regular Emacs commands (`split-window-below`, `enlarge-window`, etc.).  
You can also use the following commands from Purpose, to forcefully change the purpose of a window:
- `purpose-set-window-purpose`: change the purpose of the current window. The window's buffer is changed accordingly.
- `switch-buffer-without-purpose`: bound to `C-u C-x b`. Use this to switch a window's buffer while ignoring the current purpose of any window. `*-other-window` and `*-other-frame` variants also exist.


# Saving and loading window layouts
When Purpose save a window layout, it saves the position, size, purpose and purpose-dedication state of each window.
- `purpose-save-window-layout`: save to file the window layout of the current frame
- `purpose-load-window-layout`: load from file a window layout and make it the layout of the current frame
- `purpose-save-frame-layout`: save to file the window layouts of all frames
- `purpose-load-frame-layout`: delete all frames, load a list of window layouts from file and make new frames accordingly

# Resetting window layout
Purpose lets you reset the window layout to the previous layout you loaded.
- `purpose-reset-window-layout`: reload the latest window layout you used
- `purpose-reset-frame-layout`: reload the latest frame layout you used