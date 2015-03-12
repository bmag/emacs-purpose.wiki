An extension to Purpose is anything that uses Purpose to provide features for Emacs, or improves Purpose's functionality. An extension can be as simple as providing a purpose configuration, such as `purpose-x-magit` in [purpose-x.el](https://github.com/bmag/emacs-purpose/blob/master/purpose-x.el), or it can be more complex, such as `purpose-x-code1` (see below).

Writing an extension consists of 3 parts (or less):  
1. a purpose configuration  
2. a window layout or a frame layout  
3. purpose-related behavior  

## Purpose Configuration
An extension can define a purpose-configuration by creating an instance of `purpose-conf` and calling `purpose-set-extension-configuration`. For example, adding a configuration for magit:
```elisp
(setq magit-purpose-configuration
  (purpose-conf "magit-single"
		:regexp-purposes '(("^\\*magit" . magit))))
(purpose-set-extension-configuration :magit magit-purpose-configuration)
```
And removing a configuration:
```elisp
(purpose-del-extension-configuration :magit)
```

## Window/Frame Layout
An extension can change the window or frame layout. For changing a window layout, call `purpose-load-window-layout` or `purpose-set-window-layout`, as shown below:
```elisp
;; a window layout with one main window (edit), two side windows on the left (dired, buffers),
;; and one side window on the right (ilist)
(setq some-window-layout 
  '(nil
    (0 0 152 35)
    (t
     (0 0 29 35)
     (:purpose dired :purpose-dedicated t :width 0.16 :height 0.5 :edges
	       (0.0 0.0 0.19333333333333333 0.5))
     (:purpose buffers :purpose-dedicated t :width 0.16 :height 0.4722222222222222 :edges
	       (0.0 0.5 0.19333333333333333 0.9722222222222222)))
    (:purpose edit :purpose-dedicated t :width 0.6 :height 0.9722222222222222 :edges
	      (0.19333333333333333 0.0 0.8266666666666667 0.9722222222222222))
    (:purpose ilist :purpose-dedicated t :width 0.15333333333333332 :height 0.9722222222222222 :edges
	      (0.8266666666666667 0.0 1.0133333333333334 0.9722222222222222))))
(purpose-set-window-layout some-window-layout)
```

To generate a window layout for use in an extension, you should:  
1. split, delete and resize windows until the frame looks the way you want it  
2. use `purpose-toggle-window-purpose-dedicated` to make any window you want purpose-dedicated  
3. use `purpose-save-window-layout` to save the window layout to a file  

Additional options:
- `purpose-reset-window-layout`: Reset the window layout to the most recently used layout.

- `purpose-get-extra-window-params-function`: This variable should contain a function. Use it to
save additional window properties when callilng `purpose-save-window-layout` and `purpose-get-window-layout`.

- `purpose-set-window-properties-functions`: A hook for setting additional properties when `purpose-set-window-layout` and `purpose-load-window-layout` create a window. If you have a window that requires a special buffer, you can use this hook to create the needed buffer and show it in the window. You could also do other stuff, of course.

### Frame Layout
A frame layout is a list of window layouts. Frame layouts can be saved and loaded the same as window layouts. `purpose-load-frame-layout` is parallel to `purpose-load-window-layout`, `purpose-reset-frame-layout` is parallel to `purpose-reset-window-layout`, etc.

## Purpose-Related Behavior
Purpose has several hooks, functions and options that can be used to modify its behvior.

- `purpose-display-buffer-functions`: this hook is called every time a buffer is displayed in a window. Each function in `purpose-display-buffer-functions` is called with one argument - the window used for display. Note that the window may not be the selected window.  Internally, this hook is ran by `purpose--action-function`.

- `purpose-select-buffer-hook`: this hook is called every time Purpose displays and selects a buffer. This hook runs after functions like `switch-to-buffer`, but not after `display-buffer`.  Internally, this hook is ran by `purpose-select-buffer`.

- `purpose-display-fallback`: this variable decides what Purpose does when it didn't manage to display a buffer. Possible choices are:
 - `pop-up-window`: create a new window in current frame
 - `pop-up-frame`: create a new frame
 - `error`: signal an error
 - `nil`: fallback to `display-buffer`'s original (Purpose-less) behavior

- `purpose-action-sequences`: this variable controls which display functions Purpose tries for each "action order". You probably shouldn't change this variable, but you can. If you do change it, you must ensure that it contains at least the following action orders:
 - `switch-to-buffer`: sequence used by `purpose-switch-buffer`
 - `force-same-window`: sequence used by `purpose-switch-buffer` when called with argument non-nil `force-same-window`
 - `prefer-same-window`: sequence used by `purpose-pop-buffer-same-window`
 - `prefer-other-window`: sequence used by `purpose-switch-buffer-other-window`
 - `prefer-other-frame`: sequence used by `purpose-switch-buffer-other-frame`

- `purpose-default-action-sequence`: this variable controls the default action order used by `purpose-select-buffer` and `purpose--action-function` when no action order is specified.  This variable may be renamed to `purpose-default-action-order` in the future.

- `purpose-special-action-sequences`: \<TODO\>

- `purpose-display-at-top-height`: \<TODO\>

- `purpose-display-at-bottom-height`: \<TODO\>

- `purpose-display-at-left-width`: \<TODO\>

- `purpose-display-at-right-width`: \<TODO\>

- \<TODO\>