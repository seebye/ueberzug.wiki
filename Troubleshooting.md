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