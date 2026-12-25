# Find the hidden outage

A playable 3D model of a small company network. Every check passes, but one failure would take the payments app offline. Take devices and cables down, watch traffic reroute, and find it.

**Live:** https://krishchopda.github.io/hidden-outage/

![The network model beside its list of checks](preview.jpg)

## How it works

Everything on screen is drawn from one simulation in `index.html`:

- `route()` finds the lowest-cost path over the devices and cables that are still up (Dijkstra).
- `trace()` walks that path and checks the rules at each firewall, so a path can exist and still drop traffic.
- `sweep()` takes down every cable and device one at a time and reports which failures break a check.

Both 3D views share one three.js renderer, which stops drawing when they are off screen. Every device, cable and rule is also a normal button. If WebGL isn't available, a flat map is shown instead (add `#flat` to the address to see it).

## Run it

There is no build step. Open `index.html` in a browser.

## Note

An independent concept by Krish Chopda, made for an internship application to Forward Networks. It is not affiliated with or endorsed by them, and the network is fictional.
