# Wolf Shaper

A WCLAP port of [Wolf Shaper](https://github.com/wolf-plugins/wolf-shaper) 1.0.2 by Patrick Desaulniers (GPL-3.0-or-later). It is not an
official build.

Build: `git submodule update --init dpf`, in `dpf` the same for `dgl/src/pugl-upstream`, then `scripts/build-port.sh ../wolf-shaper` in
`circuit-forge`.

## What works

Tried by script in the kit's test page, in Chromium, WebKit and Firefox: adding, moving and deleting vertices, tension and its reset by a right click, the menu with its
four curve types, all knobs, buttons and warp selectors, oversampling by dragging and by wheel, RESET, releasing the mouse outside the
editor, the knobs' and switches' animations. Loading a state with the editor open, also while a vertex is held, and after reopening. The curve reaches the sound. With the
audio stopped by the host: drawing, loading, reopening the editor. Resizing the page, and zoom levels from 80 to 200 %.

The same mouse script gives the same curves and values as the original's editor, run natively on a Mac at 100 and 200 %. At 100 % and the
same width the pictures are the same to one shade in WebKit and Firefox, and to a few pixels in Chromium. At 200 % they differ only in the
topmost row of pixels, where the original's has a dark line. The Mac's window is 612 wide at 100 %, the page 611 as the original asks for.

`module.wasm` was compared with the original, built natively without `-ffast-math`, in 26 scenes of 30 s at 44.1, 48 and 96 kHz: six
curves, all curve and warp types, every oversampling, automation, curves changed while it plays. With the same maths library (musl) as
the module the two are at most -157 dB apart, 36 of the 78 renders are identical to the bit. With Apple's maths library the
largest difference is -66 dB, in one scene with a wave curve.

Against the released 1.0.2 for the Mac, which is built with `-ffast-math`: all scenes are at most -55 dB apart, with these exceptions at
96 kHz. In two scenes with 99 vertices the release puts out NaN from some moment on, this build doesn't. In the one that changes curves
while playing, 2815 samples are up to -18 dB apart. Built with `-ffast-math` by today's Apple clang 17, the original loses the filter of
its oversampling, because DSPFilters compares with infinity. So this build doesn't use that option.

## What doesn't

- **No resize handle in the corner.** The original leaves it out of web builds. The host can resize the page.

As in the original:

- Oversampling adds latency that isn't reported to the host.
- The editor reports no gestures, so a host can't tell where the drag of a knob begins and ends.

Not tested: the page in a native host, touch.

## What was changed

- `dpf` is a newer DPF (d4c2ce6), because the old one can't draw with WebGL. For it one call in `WolfShaperUI.cpp` lost an argument and
  the two Makefiles an option that it refuses.
- `Graph.cpp`, `Mathf.cpp`: a damaged curve in a state gives a straight line. Before, one with more than 99 vertices was written past the
  end of the array and an exponent of many digits never came to an end.
- `Oversampler`, `WolfShaperPlugin.cpp`: the buffer is made for the largest oversampling in `activate()`, not on the audio thread.
- `NanoWheel`: fractions of a wheel step, as browsers and touchpads send them, add up.

New are this folder, the workflow, and a line in the README. The original's workflow is gone.
