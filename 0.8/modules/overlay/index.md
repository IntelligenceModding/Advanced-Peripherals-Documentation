# Overlay Module

> [!NOTE]
>
> **Picture**
>
> [![!Image of the Overlay Module item](<https://docs.advanced-peripherals.de/0.8/img/previews/overlay_module.png>)](<https://docs.advanced-peripherals.de/0.8/img/previews/overlay_module.png>)

The Overlay Module allows scripts to render 3D world-space and 2D HUD (`gui = true`) objects for the wearer.

| Module ID | Alias |
| --- | --- |
| `advancedperipherals:overlay` | `"overlay"` |

---

## Events

### overlay\_resize

Fires when the wearer's Minecraft window size or GUI scale changes. Call [`getGuiSize()`](<#getguisize>) to read the updated dimensions and scale.

**Values:** *None*

```lua
os.pullEvent("overlay_resize")
local width, height, scale = smartglasses.modules.overlay.getGuiSize()
```

---

## Objects

All fields have a getter and a setter, defined as `getXxx` and `setXxx`.  
For `boolean` fields, getters use `hasXxx` for `depthTest` (`hasDepthTest`), `depthMask` (`hasDepthMask`), and `shadow` (`hasShadow`), and `isXxx` for all other boolean fields (`isEnabled`, `isGui`, `isRelativePosition`, `isRelativeRotation`, `isFilled`, `isPixelated`, `isCulling`, `isTintAll`, `isCenter`).  
Fields marked as `lerp` can distribute updates across multiple ticks (default: `2` ticks). You may get and set the lerp steps by invoking `getXxxLerpSteps` and `setXxxLerpSteps`.

---

### OverlayObject

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `boolean` | `true` | whether or not to render the object |

#### getType

```text
getType() -> string
```

returns the object's type.

#### getId

```text
getId() -> number
```

returns the object's integer ID.

---

### RenderableObject

Based on [OverlayObject](<#overlayobject>)

| Field | Type | Default | Lerp | Description |
| --- | --- | --- | --- | --- |
| `gui` | `boolean` | `false` | No | If this object should render on player's GUI/HUD space instead of world space |
| `relativePosition` | `boolean` | `false` | No | Should the object's position relative to the player's head |
| `relativeRotation` | `boolean` | `false` | No | Should the object's rotation relative to the player's head |
| `opacity` | `number` | `1` | Yes | A decimal number that determines the transparency of the object, in range of `[0.0, 1.0]` |
| `color` | `number` | `-1` | No | An integer that determines the color of the object, in format of 0xRRGGBB.<br>The default value `-1` is equivalent to `0xFFFFFF` in most cases. |
| `x` | `number` | `0` | Yes | A decimal number of the object's X position |
| `y` | `number` | `0` | Yes | A decimal number of the object's Y position |
| `z` | `number` | `0` | Yes | A decimal number of the object's Z position |
| `rotX` | `number` | `0` | Yes | A decimal number determine the degrees the object's rotation around the X-axis, in range of `[0, 360]` |
| `rotY` | `number` | `0` | Yes | A decimal number determine the degrees the object's rotation around the Y-axis, in range of `[0, 360]` |
| `rotZ` | `number` | `0` | Yes | A decimal number determine the degrees the object's rotation around the Z-axis, in range of `[0, 360]` |

#### getPos

```text
getPos() -> number, number, number
```

returns the object's `x`, `y`, `z`.

#### setPos

```text
setPos(number, number, number) -> nil
```

sets the object's `x`, `y`, `z`.

---

### CircleObject

Based on [RenderableObject](<#renderableobject>)

| Field | Type | Default | Lerp | Description |
| --- | --- | --- | --- | --- |
| `radius` | `number` | `0` | Yes | A decimal number of the circle's radius, in range of `[0, ∞)` |
| `filled` | `boolean` | `true` | No | If the circle should be filled |
| `pixelated` | `boolean` | `false` | No | If the circle should be pixelated |
| `borderWidth` | `number` | `4` | Yes | A decimal number of the circle's border width, in range of `[0, 32767]` |
| `segments` | `number` | `25` | No | Integer of the circle's segments, in range of `[0, 256]` |

---

### ItemObject

Based on [RenderableObject](<#renderableobject>)

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `item` | `string \\| nil` | `nil` | The registry ID of the item to render |

---

### LineObject

Based on [RenderableObject](<#renderableobject>)

| Field | Type | Default | Lerp | Description |
| --- | --- | --- | --- | --- |
| `endX` | `number` | `0` | Yes | A decimal number of line's X end |
| `endY` | `number` | `0` | Yes | A decimal number of line's Y end |
| `pixelated` | `boolean` | `false` | No | If the line should be pixelated |
| `width` | `number` | `4` | Yes | A decimal number of the line's width, in range of `[0, 32767]` |

#### getEndPos

```text
getEndPos() -> number, number
```

returns the object's `endX`, `endY`.

#### setEndPos

```text
setEndPos(number, number) -> nil
```

sets the object's `endX`, `endY`.

---

### RectangleObject

Based on [RenderableObject](<#renderableobject>)

| Field | Type | Default | Lerp | Description |
| --- | --- | --- | --- | --- |
| `sizeX` | `number` | `0` | Yes | A decimal number of rectangle's X size, in range of `[0, ∞)` |
| `sizeY` | `number` | `0` | Yes | A decimal number of rectangle's Y size, in range of `[0, ∞)` |

#### getSizes

```text
getSizes() -> number, number
```

returns the object's `sizeX`, `sizeY`.

#### setSizes

```text
setSizes(sizeX: number, sizeY: number) -> nil
```

sets the object's `sizeX`, `sizeY`.

---

### ThreeDimensionalObject

Based on [RenderableObject](<#renderableobject>)

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `culling` | `boolean` | `true` | If the object's hidden faces should not be seen |
| `depthTest` | `boolean` | `true` | If the object should hide behind other objects |
| `depthMask` | `boolean` | `true` | If the object should show in front of other objects |

Note: `depthTest` and `depthMask` are advanced render flags, it is recommend to search up better explanation by yourself.

---

### BoxObject

Based on [ThreeDimensionalObject](<#threedimensionalobject>)

| Field | Type | Default | Lerp | Description |
| --- | --- | --- | --- | --- |
| `sizeX` | `number` | `1` | Yes | A decimal number of the box's X size, in range of `[0, ∞)` |
| `sizeY` | `number` | `1` | Yes | A decimal number of the box's Y size, in range of `[0, ∞)` |
| `sizeZ` | `number` | `1` | Yes | A decimal number of the box's Z size, in range of `[0, ∞)` |

#### getSizes

```text
getSizes() -> number, number, number
```

returns the object's `sizeX`, `sizeY`, `sizeZ`.

#### setSizes

```text
setSizes(sizeX: number, sizeY: number, sizeZ: number) -> nil
```

sets the object's `sizeX`, `sizeY`, `sizeZ`.

---

### BlockObject

Based on [BoxObject](<#boxobject>)

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `block` | `string?` | `nil` | The registry ID of the block to render |
| `states` | `table?` | default states of the block | The states of the block |
| `tintAll` | `boolean` | `false` | Make the `color` attribute affect the whole block, not only the tintable parts |

If `color` is `-1`, the block will be shown with its original color palette.

#### getBlock

```text
getBlock() -> (string, table) | nil
```

returns the block's registry ID and its states table, or `nil` if no block is set.

#### setBlock

```text
setBlock([block: string[, states: table]]) -> nil
```

sets the block (and optionally its block states), or clears it when `block` is omitted/`nil`.

#### getStates

```text
getStates() -> table | nil
```

returns the block's states table, or `nil` if no block is set.

#### setStates

```text
setStates(states: table) -> nil
```

updates the block's states.

---

### SphereObject

Based on [ThreeDimensionalObject](<#threedimensionalobject>)

| Field | Type | Default | Lerp | Description |
| --- | --- | --- | --- | --- |
| `sectors` | `number` | `16` | No | An integer in range of `[1, 1024]` |
| `stacks` | `number` | `16` | No | An integer in range of `[1, 1024]` |
| `radius` | `number` | `1` | Yes | A decimal number of the sphere's radius, in range of `[0.001, 128]` |

---

### TextObject

Based on [ThreeDimensionalObject](<#threedimensionalobject>)

| Field | Type | Default | Lerp | Description |
| --- | --- | --- | --- | --- |
| `content` | `string` | `""` | No | The text to render |
| `fontSize` | `number` | `1` | Yes | A decimal number represents the text's font size, in range of `[0.0, 128.0]` |
| `shadow` | `boolean` | `false` | No | Whether or not render a shadow for the text |
| `center` | `boolean` | `false` | No | If the text should be centered at its position |

---

### TextureObject

Based on [ThreeDimensionalObject](<#threedimensionalobject>)

| Field | Type | Default | Lerp | Description |
| --- | --- | --- | --- | --- |
| `sizeX` | `number` | `1` | Yes | A decimal number of texture's X size, in range of `[0, ∞)` |
| `sizeY` | `number` | `1` | Yes | A decimal number of texture's Y size, in range of `[0, ∞)` |
| `width` | `number` | `0` | No | Image X-axis pixels count in range of `[0, 4096)` |
| `height` | `number` | `0` | No | Image Y-axis pixels count in range of `[0, 4096)` |

When initializing via `createTexture(fields)`, you may also pass an optional `image` table (either a 2D array `image[y][x]` or a 1D flat array with `width` and `height` set) of `0xAARRGGBB` pixel values. All pixel coordinates (`x`, `y`, `minX`, `minY`) are **1-indexed** (`[1, width]` / `[1, height]`).

#### getSizes

```text
getSizes() -> number, number
```

returns the texture's `sizeX`, `sizeY`.

#### setSizes

```text
setSizes(sizeX: number, sizeY: number) -> nil
```

sets the texture's `sizeX`, `sizeY`.

#### getImageSize

```text
getImageSize() -> number, number
```

returns the texture's `width`, `height`.

#### setImageSize

```text
setImageSize(width: number, height: number) -> nil
```

sets the texture's `width`, `height`.

#### getPixel

```text
getPixel(x: number, y: number) -> number
```

returns the texture's pixel at (`x`, `y`), in format of 0xAARRGGBB.

#### setPixel

```text
setPixel(x: number, y: number, color: number) -> nil
```

sets the texture's pixel at (`x`, `y`), in format of 0xAARRGGBB.

#### getAllPixels

```text
getAllPixels() -> table
```

returns the texture's all pixels as a 2D map that can be indexed by `pixels[y][x]`.

#### getPixels

```text
getPixels(minX: number, minY: number, width: number, height: number) -> table
```

returns the texture's sub-pixels in the range as a 2D map that can be indexed by `pixels[y][x]`.

#### setPixels

```text
setPixels(minX: number, minY: number, two_dim_data: table) -> nil
setPixels(minX: number, minY: number, width: number, height: number, one_dim_data: table) -> nil
```

sets the texture's sub-pixels in the range from a 2D map that can be indexed by `pixels[y][x]`, or from a 1D map that can be indexed by `pixels[(y - 1) * width + x]`

#### load

```text
load(data: string) -> nil
```

load texture from `data` (which is the image bytes). `width` and `height` will be set to the image's width and height afterwards.

> [!NOTE]
>
> **Info**
>
> Supported image format may vary depends on the server.  
> Default supported formats may include `bmp`, `gif`, `jpeg`, `png`, `tiff`, `wbmp`.

---

### TorusObject

Based on [ThreeDimensionalObject](<#threedimensionalobject>)

| Field | Type | Default | Lerp | Description |
| --- | --- | --- | --- | --- |
| `sides` | `number` | `32` | No | An integer in range of `[1, 1024]` |
| `rings` | `number` | `16` | No | An integer in range of `[1, 1024]` |
| `minorRadius` | `number` | `0.1` | Yes | A decimal number of inner radius of the ring, in range of `[0.001, 128]` |
| `majorRadius` | `number` | `0.5` | Yes | A decimal number of outer radius of the ring, in range of `[0.001, 128]` |

---

### TriangleObject

Based on [ThreeDimensionalObject](<#threedimensionalobject>)

> [!NOTE]
>
> Triangle objects only visible when the vertex is ordered in counter-clockwise.

| Field | Type | Default | Lerp | Description |
| --- | --- | --- | --- | --- |
| `x1` | `number` | `0` | Yes | A decimal number of the first vertex's X position |
| `y1` | `number` | `0` | Yes | A decimal number of the first vertex's Y position |
| `z1` | `number` | `0` | Yes | A decimal number of the first vertex's Z position |
| `x2` | `number` | `0` | Yes | A decimal number of the second vertex's X position |
| `y2` | `number` | `0` | Yes | A decimal number of the second vertex's Y position |
| `z2` | `number` | `0` | Yes | A decimal number of the second vertex's Z position |
| `x3` | `number` | `0` | Yes | A decimal number of the third vertex's X position |
| `y3` | `number` | `0` | Yes | A decimal number of the third vertex's Y position |
| `z3` | `number` | `0` | Yes | A decimal number of the third vertex's Z position |

#### getPos1

```text
getPos1() -> number, number, number
```

returns the object's `x1`, `y1`, `z1`.

#### setPos1

```text
setPos1(x1: number, y1: number, z1: number) -> nil
```

sets the object's `x1`, `y1`, `z1`.

#### getPos2

```text
getPos2() -> number, number, number
```

returns the object's `x2`, `y2`, `z2`.

#### setPos2

```text
setPos2(x2: number, y2: number, z2: number) -> nil
```

sets the object's `x2`, `y2`, `z2`.

#### getPos3

```text
getPos3() -> number, number, number
```

returns the object's `x3`, `y3`, `z3`.

#### setPos3

```text
setPos3(x3: number, y3: number, z3: number) -> nil
```

sets the object's `x3`, `y3`, `z3`.

---

## Functions

### createObject

```text
createObject(id: string[, object: table]) -> table
```

`id` must be a valid overlay object type ID: `advancedperipherals:block`, `advancedperipherals:box`, `advancedperipherals:sphere`, `advancedperipherals:torus`, `advancedperipherals:texture`, `advancedperipherals:triangle`, `advancedperipherals:circle`, `advancedperipherals:item`, `advancedperipherals:line`, `advancedperipherals:rectangle`, or `advancedperipherals:text`.  
`object` is an optional table containing the object's initial properties.

Returns a live handle to the created object with getters & setters to inspect and modify its properties.

---

### createBlock

```text
createBlock([object: table]) -> table
```

`object` is an optional table of initial [BlockObject](<#blockobject>) properties.

Returns a live handle to the created object with getters & setters to modify its properties.

Example:

```lua
-- a red grassblock that follows you!
smartglasses.modules.overlay.createBlock({
    relativePosition = true,
    y = -1,
    z = -3,
    color = 0xff0000,
    block = 'minecraft:grass_block'
})
```

---

### createBox

```text
createBox([object: table]) -> table
```

`object` is an optional table of initial [BoxObject](<#boxobject>) properties.

Returns a live handle to the created object with getters & setters to modify its properties.

---

### createSphere

```text
createSphere([object: table]) -> table
```

`object` is an optional table of initial [SphereObject](<#sphereobject>) properties.

Returns a live handle to the created object with getters & setters to modify its properties.

---

### createTexture

```text
createTexture([object: table]) -> table
```

`object` is an optional table of initial [TextureObject](<#textureobject>) properties.

Returns a live handle to the created object with getters & setters to modify its properties.

Example:

```lua
local texture = smartglasses.modules.overlay.createTexture({
    gui = true,
    x = 10,
    y = 10,
    sizeX = 100
})

local imageURL = 'https://www.bisecthosting.com/images/CF/Advanced_Peripherals/BH_AP_Header.png'
local response = assert(http.get(imageURL, nil, true))
texture.load(response.readAll())

texture.setSizeY(texture.getSizeX() / texture.getWidth() * texture.getHeight())
```

---

### createTorus

```text
createTorus([object: table]) -> table
```

`object` is an optional table of initial [TorusObject](<#torusobject>) properties.

Returns a live handle to the created object with getters & setters to modify its properties.

---

### createTriangle

```text
createTriangle([object: table]) -> table
```

`object` is an optional table of initial [TriangleObject](<#triangleobject>) properties.

Returns a live handle to the created object with getters & setters to modify its properties.

---

### createCircle

```text
createCircle([object: table]) -> table
```

`object` is an optional table of initial [CircleObject](<#circleobject>) properties.

Returns a live handle to the created object with getters & setters to modify its properties.

---

### createItem

```text
createItem([object: table]) -> table
```

`object` is an optional table of initial [ItemObject](<#itemobject>) properties.

Returns a live handle to the created object with getters & setters to modify its properties.

---

### createLine

```text
createLine([object: table]) -> table
```

`object` is an optional table of initial [LineObject](<#lineobject>) properties.

Returns a live handle to the created object with getters & setters to modify its properties.

---

### createRectangle

```text
createRectangle([object: table]) -> table
```

`object` is an optional table of initial [RectangleObject](<#rectangleobject>) properties.

Returns a live handle to the created object with getters & setters to modify its properties.

---

### createText

```text
createText([object: table]) -> table
```

`object` is an optional table of initial [TextObject](<#textobject>) properties.

Returns a live handle to the created object with getters & setters to modify its properties.

Example:

```lua
smartglasses.modules.overlay.createText({
    gui = true, -- true if you want draw text on the HUD instead of in the world
    x = 100,
    y = 50,
    color = 0xff00ff,
    content = 'Hello world!',
    shadow = true
})
```

---

### getObject

```text
getObject(id: number) -> table | nil
```

returns a [RenderableObject](<#renderableobject>) by the object's ID, or `nil` if the ID not exists.

---

### removeObject

```text
removeObject(id: number) -> boolean
```

remove an object by its ID and returns if the object with given ID existed

---

### clear

```text
clear() -> number
```

remove all objects, returns the number of removed object.

---

### getObjectsCount

```text
getObjectsCount() -> number
```

returns the number of all objects.

---

### getGuiSize

```text
getGuiSize() -> number, number, number
```

returns the client's width, height, and GUI scale

---

### getEyePosition

```text
getEyePosition() -> number, number, number
```

returns the player's eye position

---

### update

```text
update() -> number
```

manually update objects, returns the number of updated object.

---

### isAutoUpdating

```text
isAutoUpdating() -> boolean
```

returns if objects will be auto synced to client when its fields updating

---

### setAutoUpdate

```text
setAutoUpdate(value: boolean) -> nil
```

sets if objects will be auto synced to client

---

## Changelog/Trivia

**0.8**  
Added Overlay Module
