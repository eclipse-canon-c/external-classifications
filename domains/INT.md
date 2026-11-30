# INT — Interaction

**Work happens in:** [`eclipse-canon-c/interaction`](https://github.com/eclipse-canon-c/interaction) (planned, not yet created).

Code that runs a screen, takes input, plays audio. The furthest class from
the verified core: such libraries usually own the main loop and call the
program back once per frame or event, so contact is `callback` and
Canon-C's conventions hold on each side of the callback, not across it.

Obligations common to every `INT` code:

- The callback boundary (M-6.2): which Canon-C objects a callback may use,
  and which state survives from one frame or event to the next, and who
  owns it.
- Per-frame allocation from a caller-supplied arena reset each frame, or
  none; never hidden.
- The `display` requirement, and the window system or framebuffer it
  assumes.

---

## INT.GFX — Graphics, windowing, input, audio

**Scope.** Drawing, windows, keyboard, mouse and touch input, audio
output.

**Canon-C already provides.** Nothing.

**An extension must state:**
- who owns the main loop, the extension or the caller;
- how resources the GPU or audio device holds (textures, buffers) are
  owned and released;
- which thread may call it.

## INT.GUI — User-interface toolkits

**Scope.** Widgets, layout, text input, immediate-mode and retained-mode
interfaces.

**Canon-C already provides.** Strings and string views (`util/str/`, not
proved) and bounded builders (`data/stringbuf.h`, proved) for the text it
handles.

**An extension must state:**
- its text encoding, and what it does with invalid sequences;
- for an embedded display, its memory bound for a given screen and widget
  count.
