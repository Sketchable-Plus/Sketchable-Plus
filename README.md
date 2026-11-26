# Sketchable Plus: From Loose Marks to Layered Artwork

Start with a rough silhouette, a photograph to annotate, or a page of visual notes.
Sketchable Plus gives Windows artists a single-document workspace for drawing and painting with pen and touch.
Its customizable ribbon can stay available during detailed work or collapse when the canvas needs more room.

[![Make Room for Drawing with Sketchable Plus](https://img.shields.io/badge/Make_Room_for_Drawing-Sketchable_Plus-EA580C?style=plastic&labelColor=7C2D12)](https://sketchable-plus.github.io/Sketchable-Plus/)

## Choose the Shape of the Page

Decide whether the image is meant to become a portrait, a landscape study, or a small illustration.
The page proportions affect the composition before any brush settings do.
Leave space around the subject if the final crop is still undecided.

Sketchable Plus supports custom document sizes and separate image and canvas resizing.
Resizing the image changes its pixel dimensions; changing the canvas changes the working area.
Cropping and trimming serve different purposes from scaling the entire picture.

- Choose the intended orientation before developing small details.
- Keep a working copy before making a substantial size change.
- Compare the composition at a small viewing scale.
- Check the edges after rotating, flipping, or transposing an image.
- Leave final delivery dimensions in the project notes.

![A portrait study positioned on a canvas with room for a later crop](glade/01.jpg)

A photograph can provide the starting image for an annotation or paintover.
The documented image import formats include PNG, JPG, TIF, and BMP.
A PSD is a different case: Sketchable Plus exports it, but does not read it back.

## Let Navigation Stay Separate from Mark Making

On a Sketchable Plus Surface workspace, pen input and touch navigation share the same screen.
Learn how the current tool behaves before assuming that a drag will move the view.
An accidental stroke is easier to avoid when navigation has a deliberate gesture or control.

The app provides touch navigation, temporary tool controls, and keyboard shortcuts.
A desktop tablet workflow may rely more heavily on the latter two.
A tablet used away from the keyboard needs a layout whose essential controls remain reachable.

The supplied cursor artwork provides visual vocabulary for discussing these interaction states:

- [cursor_hand_open.png](pixmaps/cursor_hand_open.png) and [cursor_hand_closed.png](pixmaps/cursor_hand_closed.png) illustrate hand-shaped navigation indicators.
- [cursor_move_w_e.png](pixmaps/cursor_move_w_e.png) represents horizontal movement.
- [cursor_move_n_s.png](pixmaps/cursor_move_n_s.png) represents vertical movement.

These are useful references when documenting what a gesture is intended to do.
Do not infer a Sketchable Plus shortcut or gesture assignment from an icon alone.

Try alternating a long contour stroke with a short navigation movement.
Then return to the same contour and check whether the tool state is the one you expected.
Keep the ribbon expanded while learning the controls that you use most frequently.

A reduced interface is useful only while the required controls remain accessible.
Revisit its arrangement after moving between a Surface screen and a desktop display.

## Build a Color Study Before the Finished Painting

Choose a small group of colors and test it against the subject.
A limited study exposes value and temperature problems before a detailed painting becomes expensive to revise.
The palette files below are RGB reference material for comparing color choices.

Begin with values and a restrained selection:

- [Greys16.gpl](palettes/Greys16.gpl) provides a stepped grayscale reference.
- [Classic_4.gpl](palettes/Classic_4.gpl) contains four approximations of traditional figure-painting colors.
- [Muted.gpl](palettes/Muted.gpl) offers a collection labeled for subdued colors.
- [Pastels.gpl](palettes/Pastels.gpl) provides another collection to compare against a lighter study.

For a temperature exercise, make two versions of the same simple composition.
Keep the arrangement of shapes fixed so that the color change is easier to judge.

- [Warm_Colors.gpl](palettes/Warm_Colors.gpl) and [Cool_Colors.gpl](palettes/Cool_Colors.gpl) supply contrasting collections.
- [Browns_And_Yellows.gpl](palettes/Browns_And_Yellows.gpl) narrows the comparison to earthy and yellow hues.
- [Reds_And_Purples.gpl](palettes/Reds_And_Purples.gpl) offers a different hue grouping.

![Small warm and cool color studies arranged beside an unfinished sketch](glade/02.jpg)

Python with Pillow can turn the four-color reference into an image that Sketchable Plus can import.
Run this example from the repository root in an environment where Pillow is available:

```python
from pathlib import Path
from PIL import Image, ImageDraw
rows = Path("palettes/Classic_4.gpl").read_text(encoding="utf-8").splitlines()
colors = [tuple(map(int, r.split()[:3])) for r in rows if r.strip() and r.split()[0].isdigit()]
sheet = Image.new("RGB", (64 * len(colors), 64), "white")
draw = ImageDraw.Draw(sheet)
for index, color in enumerate(colors):
    draw.rectangle((index * 64, 0, index * 64 + 63, 63), fill=color)
with open("palette-reference.png", "xb") as output: sheet.save(output, format="PNG")
```

The output contains one solid swatch per palette entry.
It is an image reference, not a native Sketchable Plus palette or brush preset.
The exclusive output mode prevents replacing an existing image with that filename.

Two other compact references are [Watercolor.gpl](palettes/Watercolor.gpl) and [Zenburn.gpl](palettes/Zenburn.gpl).
Their names describe the supplied collections, not brush engines or rendering modes.

For a wider search, compare these larger color sets:

- [MyPaint_Default.gpl](palettes/MyPaint_Default.gpl) is the supplied default MyPaint palette.
- [GIMP_Default.gpl](palettes/GIMP_Default.gpl) records a default GIMP color collection.
- [All_color_choice.gpl](palettes/All_color_choice.gpl) provides a broad selection arranged in columns.

Interface-oriented collections can also supply high-contrast annotation colors.
[Gnome_Palette.gpl](palettes/Gnome_Palette.gpl), [Tango_Palette.gpl](palettes/Tango_Palette.gpl), and [Ubuntu.gpl](palettes/Ubuntu.gpl) are examples.
[Creative_Commons.gpl](palettes/Creative_Commons.gpl) includes its own attribution information in the file header.

[Visibone.gpl](palettes/Visibone.gpl) and [Visibone_2.gpl](palettes/Visibone_2.gpl) offer two further RGB arrangements.
Use the same subject when comparing them, rather than judging only the appearance of the swatch grid.
The [cursor_color_picker.png](pixmaps/cursor_color_picker.png) artwork is a reference for the color-sampling tool metaphor.

## Save a Tool for the Stroke You Repeat

A useful brush preset represents a repeatable mark: a contour, a broad block-in, or a soft transition.
Start by changing one setting and comparing the resulting stroke with the previous version.
Use the stroke preview before committing to a long passage of drawing.

Sketchable Plus supports up to eight custom presets for each tool.
Keep recognizable differences between presets so that selecting one has a clear purpose.
A large collection of nearly identical settings is harder to navigate during a painting session.

The tool artwork distinguishes several common editing ideas:

- [cursor_pencil.png](pixmaps/cursor_pencil.png) provides a pencil-shaped cursor reference.
- [cursor_eraser.png](pixmaps/cursor_eraser.png) provides an erasing cursor reference.
- [cursor_crosshair_precise_open.png](pixmaps/cursor_crosshair_precise_open.png) provides a precise positioning reference.

![A brush preview showing a narrow contour stroke and a broad painted mark](glade/03.jpg)

Try a short exercise with one outline preset and one larger painting preset.
Draw a shape, fill its main color, and refine an edge without changing the whole tool collection.
Keep a note of which preset handled each part of the exercise.
A Sketchable Plus review becomes more useful when it compares repeated marks rather than only finished screenshots.

The app can save one brush preset, the presets associated with one tool, or presets across all tools.
Use the scope that matches the work you want to preserve or share.
An artwork export and a brush-preset backup preserve different parts of the session.

## Keep Revisions on Their Own Layers

Separate a preliminary sketch from the marks intended for the finished image.
Place additions that may change independently on separate layers.
This is especially useful when working over an imported photograph.

Sketchable Plus supports up to 32 layers.
Reserve that capacity for meaningful separation rather than making a new layer for every tiny mark.
The layer count alone does not explain the structure of an illustration.

A simple arrangement might contain the reference image, construction sketch, painted forms, and final accents.
That is a suggested organization, not a required template.
Keep an editable document before flattening the result.

The supplied layer artwork can help explain editing concepts in project notes:

- [layers.png](pixmaps/layers.png) represents a layer stack.
- [layer_duplicate.png](pixmaps/layer_duplicate.png) represents duplication.
- [cursor_alpha_lock.png](pixmaps/cursor_alpha_lock.png) illustrates the alpha-lock tool concept.

These references do not establish identical controls in every painting application.
Describe the actual command used in Sketchable Plus when documenting a revision.
After exporting to another editor, compare the resulting layer structure before continuing detailed work.

## Decide What the Next Application Must Receive

Preserving an editable painting and sharing a finished image require different files.
Keep the native document available even when another format becomes the delivery copy.

| What must survive | File choice | Practical consequence |
| --- | --- | --- |
| Layers, palette information, and canvas textures in Sketchable Plus | SDA | Retains the app's native document information |
| Layer information for another editor | PSD export | Supports a layered handoff; Sketchable Plus cannot reopen the PSD |
| A flat image for viewing or further image processing | PNG, JPG, or TIF export | Does not preserve the editable layer stack |
| Custom tool behavior | Brush-preset export | Requires a separate export from the artwork |

The [developer FAQ](https://siliconbenders.com/how-to/frequntly-asked-questions) documents these distinctions.
Treat PSD as a handoff direction rather than a guaranteed round trip.
Retain the SDA file when you expect to resume painting in Sketchable Plus.

For a small review copy, first export a flat PNG from the app.
ImageMagick 7 can create a separate preview without modifying that exported source:

```powershell
magick "painting-export.png" -thumbnail "1200x1200>" "painting-review.png"
```

The size expression fits the image inside a 1,200-pixel square while retaining its proportions.
The greater-than modifier avoids enlarging an image that is already smaller.
This produces a review image, not a layered working document.

Open the review copy at its intended viewing size before sending it.
Check whether small lines still read clearly and whether the crop communicates the subject.
For a layered handoff, inspect the PSD in its destination editor as a separate step.

Keep the working document, preset exports, and delivery images together under a recognizable project name.
Use distinct filenames for successive revisions when the change needs to remain reversible.
When weighing the Sketchable Plus price, consider the complete workflow from drawing to editable delivery.
Do not replace the only editable copy with a flattened delivery file.

## Related Search Terms

Sketchable Plus, Sketchable Plus, sketchable plus surface, sketchable plus price, sketchable plus review, digital-painting, drawing, painting, art, illustration, brushes, graphics-tablet, image-editor, raster-graphics, windows
