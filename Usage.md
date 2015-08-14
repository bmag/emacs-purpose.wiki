<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc/generate-toc again -->
**Table of Contents**

- [What is a "purpose"?](#what-is-a-purpose)
- [Basic usage](#basic-usage)
- [Creating Custom Commands](#creating-custom-commands)
    - [Imitate purpose-find-file-overload](#imitate-purpose-find-file-overload)
- [Combining with other Emacs features and packages](#combining-with-other-emacs-features-and-packages)
    - [winner-mode](#winner-mode)
    - [windmove](#windmove)
    - [golden-ratio](#golden-ratio)

<!-- markdown-toc end -->

## What is a "purpose"?
Before you understand how to use Purpose, you need to understand what we call a "purpose":

> Every window and every buffer has a purpose.  
When we use buffers, we use them for something - we call that a "purpose". Some buffers you edit (code, text), others are a terminal (shell, python interpreter, etc.), and so on.  
The purpose of a buffer doesn't change - it is determined by the purpose configuration. However, the purpose of a window does change - it always has its buffer's purpose.

The default purpose of buffer, if it couldn't be determined by the purpose configuration, is `'general`.

## Basic usage
Purpose works as a global minor mode. Turn it on and off with <kbd>M-x purpose-mode</kbd>.  
The main thing that Purpose does is keep your window layout the way you like it, even when you switch buffers.  
Using Purpose has four aspects:  

1. Setting your window layout  
Open, close and resize windows however you like, so the window layout is comfortable. You can also save your window layout to a file (<kbd>M-x purpose-save-window-layuot</kbd>), or load a previously saved layout (<kbd>M-x purpose-load-window-layout</kbd>).  

2. Switching buffers  
Don't worry about it. You decide which buffer to open, Purpose opens it in the correct window. Purpose overrides the regular switching commands (<kbd>C-x b</kbd>, <kbd>C-x 4 b</kbd>, <kbd>C-x C-f</kbd>, etc.), so you don't have to learn new keybindings.  
But how Purpose knows where to your buffer? It checks the buffer's purpose, then looks for a window with the same purpose. If it can't find one, it will use another window or create a new one.  

3. Dedicated windows  
You can dedicate a window to its current buffer (<kbd>C-c , D</kbd>), which means that Purpose will not use it to display other buffers, even if they have the same purpose.  
You can also dedicate a window to its current purpose (<kbd>C-c , d</kbd>), which means that Purpose will use it only for buffers with the same purpose.  
In short: the purpose of non-dedicated windows can change, the purpose of dedicated windows can't change.  
If you want a window to retain its purpose, dedicate it with <kbd>C-c , d</kbd>.  
By the way, <kbd>C-c , d</kbd> and <kbd>C-c , D</kbd>` also undedicate dedicated windows.

4. Configuration  
Purpose comes with a default configuration. This configuration determines the purpose of each buffer. You can change this configuration. See [Purpose Configuration](https://github.com/bmag/emacs-purpose/wiki/Purpose-Configuration) for more.

For a full list of keys and commands, see [Keys & Commands](https://github.com/bmag/emacs-purpose/wiki/Keys-&-Commands).

## Creating Custom Commands
Purpose ships with some macros to help you write your own purpose-related commands.

- `without-purpose`: For code that needs Purpose to be disabled temporarily

  Example: open `*Messages*` buffer in current window, even if the current window is purpose-dedicated
  or if there is another window that matches `*Messages*` buffer's purpose:
  ```elisp
  (without-purpose (switch-to-buffer "*Messages*"))
  ```

- `without-purpose-command`: To run a command with Purpose temporarily disabled

  Example: open window according to original `dired-find-file` rules:
  ```elisp
  (defalias 'dired-find-file-without-purpose
    (without-purpose-command #'dired-find-file))
  ```
  Running <kbd>M-x dired-find-file-without-purpose</kbd> from Dired will usually open the file in
  the same window instead of Dired buffer.

- `define-purpose-prefix-overload`: Bind several commands to the same key, distinguish by prefix argument

  Example: <kbd>C-.</kbd> to call `switch-to-buffer`, <kbd>C-u C-.</kbd> to call `find-file`, and
  <kbd>C-u C-u C-.</kbd> to call `recentf-open-files`:
  ```elisp
  (define-purpose-prefix-overload open-stuff
    '(switch-to-buffer find-file recentf-open-files))
  
  (global-set-key (kbd "C-.") #'open-stuff)
  ```
  <kbd>C-u 2 C-.</kbd> or <kbd>C-2 C-.</kbd> will work the same as <kbd>C-u C-u C-.</kbd>

### Imitate purpose-find-file-overload
Command `purpose-find-file-overload` lets you use <kbd>C-x C-f</kbd> to open a file,
and use <kbd>C-u C-x C-f</kbd> to open a file with Purpose temporarily disabled. You can create
your own commands with similar behavior.

For example, <kbd>RET</kbd> in a Dired buffer normally calls `dired-find-file`. But what 
if sometimes you don't want Purpose to decide where to display the file? The following
 code snippet lets you invoke `dired-find-file` with Purpose disabled via <kbd>C-u RET</kbd>,
while retaining regular `dired-find-file` at <kbd>RET</kbd>:

```elisp
(defalias 'dired-find-file-without-purpose
  (without-purpose-command #'dired-find-file))

(define-purpose-prefix-overload dired-find-file-overload
  '(dired-find-file dired-find-file-without-purpose))

(with-eval-after-load 'dired
  (define-key dired-mode-map [remap dired-find-file] #'dired-find-file-overload))
```

## Combining with other Emacs features and packages
Here are several Emacs features and packages that might go well with Purpose.

### winner-mode
Winner-mode is good for undoing (and redoing) changes in the window layout, which could come in handy, and works well with Purpose. You can read about it in [EmacsWiki](http://www.emacswiki.org/emacs/WinnerMode) and [Irreal](http://irreal.org/blog/?p=1557).

### windmove
Windmove lets you use *\<shift\> + \<arrow key\>* to switch between windows, which is really convenient for selecting windows. You can read about it in [Irreal](http://irreal.org/blog/?p=1562) too.

### golden-ratio
[golden-ratio](https://github.com/roman/golden-ratio.el) is a package that automatically resizes windows according to the golden-ratio, so that the selected window is always more prominent than the other windows. If you use `purpose-x-golden-ratio-setup` from [window-purpose-x.el](https://github.com/bmag/emacs-purpose/blob/master/window-purpose-x.el) it actually works pretty well with Purpose.

### Desktop Save Mode
Desktop Save Mode is a built-in feature that persists your Emacs session across restarts. You can read about it [here](http://www.gnu.org/software/emacs/manual/html_node/emacs/Saving-Emacs-Sessions.html#Saving-Emacs-Sessions). When restoring a previous session, the purpose-dedication state of a window is also restored.