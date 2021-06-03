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