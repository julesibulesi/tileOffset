<img width="1920" height="1080" alt="titlecard" src="https://github.com/user-attachments/assets/04066139-fdce-46a2-a464-3fe7410af782" />

# tileOffset
A Blink-powered transform node with wrapping edges, for Nuke.

A Blink node wrapped in a group, with the standard controls of Nuke's built-in Transform node. Empty areas get filled with the neighboring pixels of the transformed image. It implements a few different filtering methods, since it can become a bit slow at large resolutions. But I've used it on 24k HDRIs with no issues.

This works well for shifting HDRIs around, creating seamless textures / images, or filling the frame with little video tiles. There's an option to mirror the wrapped-around parts, for simple caleidoscope-like effects (like in the card above and the gif below).

The motion blur is a bit of a hack, using a MotionBlur2D and VectorBlur node inside the group, but has been working without problem for me.
I've seen similar nodes out there, but most of them with a more limited feature-set, so I hope this will come in handy for some tasks.

Tested on Windows and MacOS, but should run without problem on Linux, as well. Please let me know if you find any bugs, or things not working as expected.

<img width="1112" height="659" alt="Screenshot 2026-12-03 at 18 52 55" src="https://github.com/user-attachments/assets/b42bbbf2-8b41-4a98-8ea5-3c4476491c15" />
