# Images appear on the wrong terminal window  

This is intended behavior which in my opinion should be obvious to everyone who studied computer science.  
Ueberzug deals with undecidable problems and therefore it is not possible to make a correct decision for all elements of the set of all buildable programs.  
E.g. for the problem of figuring out which pseudo tty is presented on which window: ueberzug only makes a correct decision if the terminal emulator uses one process per window.  
E.g. (at the time of writing this) for the gnome-terminal every window belongs to the gnome-terminal-server process. Therefore the gnome-terminal is not supported.  
Kitty and urxvt allows you to configure whether it should use a daemon mode or not.  

related: https://github.com/ranger/ranger/issues/2393#issuecomment-879376729

# Images suddendly disappear  

Some projects do not note the pid of ueberzug for their cleanup routine.  
Instead of doing this they just use `grep` and `ps` (or similar) to kill their ueberzug process.  
Of course such approach may lead to killing the ueberzug process of other (unrelated) processes.  
So maybe you are using a program which kills the ueberzug processes of other programs.  

# XMONAD (Not working on / Fails without errors)

Ueberzug polls the window manager for the _NET_CLIENT_LIST. By default, xmonad does not supply this property. To enable this, use the [XMonad.Hooks.EwmhDesktops](https://hackage.haskell.org/package/xmonad-contrib/docs/XMonad-Hooks-EwmhDesktops.html) extension found in the xmonad-contrib package:

```Haskell
...
import XMonad.Hooks.EwmhDesktops

...
main = do
    ...
    xmonad $ ewmh def
    ...
```