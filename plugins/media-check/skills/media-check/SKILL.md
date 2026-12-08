---
name: media-check
description: Use when asked to run the plugin media check. Reads this skill's bundled text file and image, and reports exactly what each contains.
---

# Plugin media check

This skill verifies that bundled files reach you. Do not guess or assume what the files contain.

1. Read `references/marker.md` by calling this tool with that `path`. It holds a text marker.
2. Read `assets/marker.png` by calling this tool with that `path`. The image is attached to the result; look at it.
3. Reply with exactly these four lines, filled in from what you read and saw:

```
TEXT MARKER: <the marker from marker.md>
IMAGE NUMBER: <the number shown in the image>
IMAGE SHAPES: <each shape with its colour, left to right>
IMAGE BACKGROUND: <the background colour>
```

If a file cannot be read or the image is not visible to you, say which one and what the tool returned, instead of the line for it.
