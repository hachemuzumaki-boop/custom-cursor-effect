# Custom cursor effect

A small dot that follows the mouse exactly, and a ring that catches up a moment later. The ring grows on links, changes colour on dark and light backgrounds, and can show a word such as "View" or "Drag".

It's the cursor I use on [my portfolio](https://mohamed-hachem.netlify.app/). One HTML file, plain CSS and JavaScript, no library.

![The cursor moving over buttons and project tiles](preview.gif)

**[Try the live demo](https://hachemuzumaki-boop.github.io/custom-cursor-effect/)** · **[Download the ZIP](https://github.com/hachemuzumaki-boop/custom-cursor-effect/raw/main/custom-cursor-effect.zip)**

## Try it

1. Download the ZIP and unzip it.
2. Double-click `index.html`. It opens in your browser.
3. Move the mouse over the buttons, the two tiles and the text field.

You need a computer with a mouse. The effect stays off on phones and tablets.

## Add it to your website

Open `index.html` in a text editor. The two parts you need are marked with big comments.

1. Copy the block marked **1. CURSOR STYLES** into the `<head>` of your page.
2. Copy the block marked **2. CURSOR SCRIPT** just before `</body>`.
3. Save and reload. The script creates the cursor itself, so there is no HTML to add.

The block marked "Demo page styles" is only for the example page. Leave it out.

## Show a word in the ring

Add `data-cursor` to any element. Keep the word short, 12 characters at most.

```html
<a href="/project" data-cursor="View">My project</a>
```

## Use it over photos and gradients

The script reads the background colour to choose the light or dark version of the cursor. It can't read a photo or a gradient, so tell it which one to use:

```html
<section data-cursor-theme="dark">...</section>
<section data-cursor-theme="light">...</section>
```

`dark` means the background is dark, so the ring turns white.

## Change the look

These are at the top of the styles:

| Setting | What it does | Default |
| --- | --- | --- |
| `--cc-accent` | Main colour | `#ff5b14` |
| `--cc-dot` | Size of the dot | `8px` |
| `--cc-ring` | Size of the ring | `38px` |
| `--cc-ring-hover` | Ring over links and buttons | `62px` |
| `--cc-ring-label` | Ring when it shows a word | `96px` |

These are at the top of the script:

| Setting | What it does | Default |
| --- | --- | --- |
| `FOLLOW_SPEED` | How fast the ring follows. `0.05` is floaty, `0.4` is quick, `1` has no delay | `0.16` |
| `PRESS_SCALE` | Ring size while the mouse button is down | `0.84` |
| `CLICKABLE` | Which elements make the ring grow | links, buttons, labels |

## Change it with an AI assistant

Paste one of these into ChatGPT, Claude or another assistant, replace the words in [brackets], and add the full content of `index.html` below it.

**Match my brand**

```text
Below is a single HTML file with a custom cursor effect.
Change only the cursor, not the demo page.
- Main colour: [#0a7cff]
- Feeling: [calm and slow / quick and sharp]
- Ring size: [smaller / bigger]
Edit the CSS variables at the top of the cursor styles and the constants at the top of the script. Only touch other lines if you have to.
Keep these behaviours: off on touch screens, off with prefers-reduced-motion, normal cursor in form fields.
Give me the full file, then list what you changed.
```

**Change the shape**

```text
Below is a single HTML file with a custom cursor effect.
Replace the ring with [a rounded square / a crosshair / my logo as inline SVG].
It must still follow with the same delay, grow on links, and show the word from data-cursor.
Animate only transform and opacity where possible so it stays smooth.
Keep it off on touch screens and with prefers-reduced-motion.
Give me the full file, then explain in 3 lines how the new shape works.
```

**Put it in my site**

```text
Below are two files: a custom cursor demo, and my own page.
Add the cursor to my page.
- Copy only the parts marked "1. CURSOR STYLES" and "2. CURSOR SCRIPT".
- Add data-cursor="[View]" to my [project cards].
- Add data-cursor-theme="dark" or "light" to sections that have a photo or gradient background.
- Don't change my layout, text or colours.
Give me my full page back, then list every line you added.
```

## If something is wrong

- **Nothing shows.** Check that you're using a mouse and that your system isn't set to reduce motion. The script stops in both cases.
- **The ring is hard to see on a photo.** Add `data-cursor-theme` to that section.
- **There are two cursors over an embedded video or map.** A page can't control the cursor inside an iframe, so the custom one hides there and the normal one shows.

## Good to know

- Tested in Chrome on Windows.
- The demo page loads its font from Google Fonts. The effect works without it.

## Licence

[MIT](LICENSE). Use it in personal or client projects.

Made by [Mohamed Hachem Haouami](https://mohamed-hachem.netlify.app/), web designer.
