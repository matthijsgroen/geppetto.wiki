The composition screen is where you wire up all the moving parts of your image.

It has the same tree structure on the side as the layers. You can move the
layers and folders here to change the stacking order of the layers.

## Moving layers

By default, a layer is positioned with its center to the center of the image. So
if you create all the layer surfaces in the layer screen you will notice that
they are stacked on eachother at the center.

When you select a layer from the tree on the left, you can move the layer around
by holdin Shift while dragging. (This also works for folders).

For precision movement, use the pane in the bottom left, which should have the
title of the layer as name. There you can manipulate the X and Y by entering new
coordinates, or using the up/down arrows.

## Adding mutations

In the "Composition" pane on the left, you can reorder layers, place them in
folders and add mutations:

- `⚪️ +` Add Mutation to selected layer or folder
- `📁 +` Add folder
- `🗑` Delete the selected mutation or an _empty_ folder. You can only delete
  layers from the Layers screen (on purpose).
- `⬆` Move layer/folder up
- `⬇` Move layer/folder down

Each mutation type has a different effect on the surface(s) they are applied to.
When you add a mutation you will see a colored dot added to the center of an
image. This dot is the 'origin' of the effect. (For instance the point of
rotation). You can move the origin by using Shift while dragging with the
mutation selected, or by adjusting the origin manually in the bottom left panel.

### 🟢 Translation mutation

The green circle means translation. With the translation mutator, you can move
the layer or folder. If you enable the radius option, only the points within the
radius around the origin are moved.

### 🔴 Rotation mutation

The red circle means rotation. You can use this to rotate a layer or folder
around its origin (The red dot).

### 🟣 Stretch mutation

The purple circle means stretch. You can stretch all points of a layer or folder
using the origin as center of the stretch. 1 is the default size, 0.5 is half
(scale down) 2 is double the size (scale up). You can use negative values to
mirror surfaces.

### ⚪️ Opacity mutation

The white circle means opacity. You can change the opacity of an entire layer or
folder. The origin is changeable, but it will not affect the result.

### 🟠 Deformation mutation

The orange circle means deformation. It is like translation with radius, only
its effect will linear decline from the origin towards the radius.
