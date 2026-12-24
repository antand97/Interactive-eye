# Interactive Eye

A realistic human eye in a single HTML file. It looks at your mouse, blinks, changes color and cries, and you can zoom in smoothly until you see single cells.

**[Open the live demo](https://mhnoni.github.io/Interactive-eye/)**, or download [`index.html`](index.html) and open it in your browser. There is nothing to install.

> [!NOTE]
> This was made by AI. It is not scientifically accurate.

This copy is a modified version: the text inside the eye has been translated into Italian, and a slit-lamp view of the crystalline lens has been added (key <kbd>3</kbd>). The original is by [Mohammed Hashim](https://github.com/mhnoni/Interactive-eye).

## Controls

| What | Mouse and keyboard | Touch |
| --- | --- | --- |
| Make it look around | Move the mouse | Drag a finger |
| Blink | Left-click or <kbd>Space</kbd>, hold to keep the eye closed | Tap |
| Change the eye color | Right-click or <kbd>C</kbd> | Press and hold |
| Zoom in and out | Mouse wheel, <kbd>↑</kbd> <kbd>↓</kbd> or <kbd>+</kbd> <kbd>-</kbd> | Pinch with two fingers |
| Go into the iris | <kbd>1</kbd> | The **1 Iris** button |
| Go through the pupil | <kbd>2</kbd> | The **2 Pupil** button |
| Show the lens at the slit lamp | <kbd>3</kbd>, then move the mouse to move the slit | The **3 Cristallino** button, then drag |
| Make it cry | <kbd>T</kbd> | |

## Features

### The eye

- **It follows your mouse** the way a real eye does: quick jumps, smooth tracking and tiny natural movements. The eyelids move along.
- **It has a life of its own.** When the mouse rests for 2 seconds, the eye looks back at you, glances around, and blinks by itself now and then.
- **Eight eye colors:** teal and gold, ice blue, green, hazel, amber, dark brown, steel gray and violet. Each new color spreads outward from the pupil.
- **The pupil reacts to light.** It widens while the eye is closed and tightens again when it opens.
- **It can cry.** Tears gather on the lower lid first, then a few run down from the inner corner beside the nose.
- **Fine detail everywhere:** iris fibers, lashes, skin creases and pores, the wet shine and reflections on the eye, and even the two tiny openings near the nose where tears drain away.

### The zoom

One smooth zoom goes from the whole eye down to the inside of a cell. There are two ways in:

| Stage | <kbd>1</kbd> Into the iris | <kbd>2</kbd> Through the pupil |
| --- | --- | --- |
| 1 | Eye | Eye |
| 2 | Iris | Pupil |
| 3 | Collarette and crypts | Through the lens |
| 4 | Stromal fibers | Retina |
| 5 | Living tissue, with drifting red blood cells | Fovea |
| 6 | Melanocyte, a pigment cell | Photoreceptors |
| 7 | Inside the cell | Cones and rods |
| 8 | | Between the cells |
| 9 | | Where light is caught |

- A short caption explains what you see at every stage.
- A scale bar shows how small everything is, and a marker on the right shows how deep you are.
- The cones and rods look like a colorized electron microscope picture.

### The lens at the slit lamp

Key <kbd>3</kbd> darkens the room, dilates the pupil and shows the lens in optical section: cornea, anterior chamber, capsule, cortex with its zones of discontinuity, and nucleus. A panel controls:

- **Age** (20 to 70): the lens grows thicker and yellower.
- **Distance of the object:** the ciliary muscle contracts, the zonule slackens and the lens rounds up, as far as the age allows. Past that point the panel says how many dioptres are missing (presbyopia).
- **Cataract:** nuclear, cortical or posterior subcapsular, from early to advanced.

What the numbers rest on, and where they stop:

- Radii, thickness and chamber depth follow regressions by Dubbelman et al. ([2001](https://doi.org/10.1097/00006324-200106000-00013), [2003](https://doi.org/10.1016/s0042-6989(03)00428-0), [2005](https://doi.org/10.1016/j.visres.2004.07.032)), measured between 16 and 65 years. Changes of the equator and the ciliary ring follow [Richdale et al. 2013](https://doi.org/10.1167/iovs.12-10619).
- The amplitude of accommodation is Hofstetter's mean, 18.5 − 0.3 × age. It is an average, for an emmetropic eye.
- Brightness, colors and clouding are drawn by eye. The three degrees of cataract are **not** LOCS III grades.
- The section is seen at an angle, so the scale bar holds for heights, not for depths. The distortion by the cornea and the lens itself is left out.

### Under the hood

- One file of about 580 KB with no libraries and no image files. Everything is drawn live on the graphics card with WebGL2, and it works offline.
- It lowers its resolution by itself when a computer is too slow, so the motion stays smooth.
- It respects the system setting for reduced motion.
- It needs an up-to-date browser with WebGL2 and hardware acceleration. Tested in Chrome on Windows.

## How it was made

Made with **Claude Opus** on **max** effort in **ultra** mode. This was the starting prompt:

> Make me a beautiful, interactive, highly detailed eye in HTML. It should follow the mouse cursor wherever it moves. Left-click to blink, and right-click to change the eye color. I should also be able to zoom in until I can see individual cells.
>
> Press 1 or 2 on the keyboard:
>
> * 1: Zoom in on the iris.
> * 2: Zoom in on the pupil.
>
> Use the mouse wheel to zoom in and out. The zooming should be smooth, with multiple progressive stages of magnification until individual cells become visible.
>
> Feel free to do deep research if needed.

Dozens of prompts followed to improve it and to add features. In total it took about eight 5-hour limits on the $100 plan.

## License

[Free Use & Modification License (FUML) 1.0](LICENSE), © 2026 Mohammed Hashim

- Free for personal and commercial projects. You may use, change, share and sell it.
- Credit Mohammed Hashim, say if you changed it, and keep this license with it.
- **No NSFW:** it may not be used for pornographic, sexually explicit or other adult content.
