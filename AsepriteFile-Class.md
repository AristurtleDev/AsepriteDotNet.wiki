## Definition

<sub>Namespace: `AsepriteDotNet.Document`</sub><br/>
<sub>Assembly: AsepriteDotNet.dll</sub><br/>
<br/>

The `AsepriteFile` class represents the contents of an aserpite file. It provides access to the sprite's size, color depth, frames, layers, tags, slices, tilesets, and warnings.

_This class cannot be inherited_

## Syntax

```csharp
public sealed class AsepriteFile
```

<sub>Inheritance: `Object` → `AsepriteFile`</sub><br/>
<br/>

## Properties

| Property                  | Summary                                                                                                                    |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| [Size](#size)             | Gets the width and height, in pixels, of the sprite in this [`AsepriteFile`](AsepriteFile-Class).                          |
| [ColorDepth](#colordepth) | Gets the [`ColorDepth`](ColorDepth-Enum) (bits per pixel) used by this [`AsepriteFile`](AsepriteFile-Class).               |
| [Frames](#frames)         | Gets a read-only collection of all [`Frame`](Frame-Class) elements for this [`AsepriteFile`](AsepriteFile-Class).          |
| [Layers](#layers)         | Gets a read-only collection of all [`Layer`](Layer-Class) elements for this [`AsepriteFile`](AsepriteFile-Class).          |
| [Tags](#tags)             | Gets a read-only collection of all [`Tag`](Tag-Class) elements for this [`AsepriteFile`](AsepriteFile-Class).              |
| [Slices](#slices)         | Gets a read-only collection of all [`Slice`](Slice-Class) elements for this [`AsepriteFile`](AsepriteFile-Class).          |
| [Tilesets](#tilesets)     | Gets a read-only collection of all [`Tileset`](Tileset-Class) elements for this [`AsepriteFile`](AsepriteFile-Class).      |
| [Warnings](#warnings)     | Gets a read-only collection of all warnings that were procduced while importing this [`AsepriteFile`](AsepriteFile-Class). |
| [Palette](#palette)       | Gets the [`Palette`](Palette-Class) for this [`AsepriteFile`](AsepriteFile-Class).                                         |

### Size

<details><summary>View Details</summary>
Gets the width and height, in pixels, of the sprite in this [`AsepriteFile`](AsepriteFile-Class).

```csharp
public Size Size { get; }
```

</details>

### ColorDepth

<details><summary>View Details</summary>
Gets the [`ColorDepth`](ColorDepth-Enum) (bits per pixel) used by this [`AsepriteFile`](AsepriteFile-Class)

```csharp
public ColorDepth ColorDepth { get; }
```

</details>

### Frames

<details><summary>View Details</summary>
Gets a read-only collection of all [`Frame`](Frame-Class) elements in this [`AsepriteFile`](AsepriteFile-Class)

```csharp
public ReadOnlyCollection<Frame> Frames { get; }
```

</details>

### Layers

<details><summary>View Details</summary>
Gets a read-only collection of all [`Layer`](Layer-Class) elements in this [`AsepriteFile`](AsepriteFile-Class)

```csharp
public ReadOnlyCollection<Layer> Layers { get; }
```

</details>

### Tags

<details><summary>View Details</summary>
Gets a read-only collection of all [`Tag`](Tag-Class) elements in this [`AsepriteFile`](AsepriteFile-Class)

```csharp
public ReadOnlyCollection<Tag> Tags { get; }
```

</details>

### Slices

<details><summary>View Details</summary>
Gets a read-only collection of all [`Slice`](Slice-Class) elements in this [`AsepriteFile`](AsepriteFile-Class)

```csharp
public ReadOnlyCollection<Slice> Slices { get; }
```

</details>

### Tilesets

<details><summary>View Details</summary>
Gets a read-only collection of all [`Tileset`](Tileset-Class) elements in this [`AsepriteFile`](AsepriteFile-Class)

```csharp
public ReadOnlyCollection<Tileset> Tilesets { get; }
```

</details>

### Tilesets

<details><summary>View Details</summary>
Gets a read-only collection of all warnings that were produced while importing this [`AsepriteFile`](AsepriteFile-Class)

```csharp
public ReadOnlyCollection<string> Warnings { get; }
```

</details>

### Palette

<details><summary>View Details</summary>
Gets the [`Palette`](Palette-Class) for this [`AsepriteFile`](AsepriteFile-Class).

```csharp
public Palette Palette { get; }
```

</details>

## Methods

| Method                                                                      | Summary                                                                                                                                                                                                                                                                                                               |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`FlattenFrame(int, bool)`](#flattenframeint-bool)                          | Flattens the [`Frame`](Frame-Class) at the specified `index` by blending each [`Cel`](Cel-Class) in the [`Frame`](Frame-Class), starting with the top most [`Cel`](Cel-Class) and blending down. The result is a new `Array` of `Color` elements representing the final flattened image of the [`Frame`](Frame-Class) |
| [`FlattenFrame(Frame, bool)`](#flattenframeframe-bool)                      | Flattens the specified [`Frame`](Frame-Class) by blending each [`Cel`](Cel-Class) in the [`Frame`](Frame-Class), starting with the top most [`Cel`](Cel-Class) and blending down. The result is an `Array` of `Color` elements representing the final flattened image fo the [`Frame`](Frame-Class)                   |
| [`ToAsepritesheet(SpritesheetOptions)`](#toasepritesheetspritesheetoptions) | Creates a new [`Asepritesheet`](Asepritesheet-Class) class instnce from the data within this [`AsepriteFile`](AsepriteFile-Class).                                                                                                                                                                                    |

### FlattenFrame(int, bool)

Flattens the [`Frame`](Frame-Class) at the specified `index` by blending each [`Cel`](Cel-Class) in the [`Frame`](Frame-Class), starting with the top most [`Cel`](Cel-Class) and blending down. The result is a new `Array` of `Color` elements representing the final flattened image of the [`Frame`](Frame-Class)

```csharp
public Color[] FlattenFrame(int frameIndex, bool onlyVisibleLayers)
```

**Parameters**

| Name                | Type   | Summary                                                                                                               |
| ------------------- | ------ | --------------------------------------------------------------------------------------------------------------------- |
| _frameIndex_        | `int`  | The index of the [`Frame`](Frame-Class) to flatten                                                                    |
| _onlyVisibleLayers_ | `bool` | Whether only the [`Cel`](Cel-Class) elements that are on a [`Layer`](Layer-Class) that is visible should be included. |

**Returns**

| Type      | Summary                                                                                                              |
| --------- | -------------------------------------------------------------------------------------------------------------------- |
| `Color[]` | A new `Array` of `Color` elements that represent the image of the [`Frame`](Frame-Class) once it has been flattened. |

### FlattenFrame(Frame, bool)

Flattens the specified [`Frame`](Frame-Class) by blending each [`Cel`](Cel-Class) in the [`Frame`](Frame-Class), starting with the top most [`Cel`](Cel-Class) and blending down. The result is an `Array` of `Color` elements representing the final flattened image fo the [`Frame`](Frame-Class)

```csharp
public Color[] FlattenFrame(Frame frame, bool onlyVisibleLayers)
```

**Parameters**

| Name                | Type   | Summary                                                                                                               |
| ------------------- | ------ | --------------------------------------------------------------------------------------------------------------------- |
| _frame_             | `int`  | The [`Frame`](Frame-Class) to flatten.                                                                                |
| _onlyVisibleLayers_ | `bool` | Whether only the [`Cel`](Cel-Class) elements that are on a [`Layer`](Layer-Class) that is visible should be included. |

**Returns**

| Type      | Summary                                                                                                              |
| --------- | -------------------------------------------------------------------------------------------------------------------- |
| `Color[]` | A new `Array` of `Color` elements that represent the image of the [`Frame`](Frame-Class) once it has been flattened. |

## Examples

The following example demonstrates loading an Aseprite file from disk and writting information read from the file to the console.

```csharp
using AsepriteDotNet.Document;

//  Load the Aseprite file
AsepriteFile aseFile = AsepriteFile.Load("sprite.aseprite");

//  Output canvas size
Console.WriteLine($"Canvas Size: {aseFile.Size}");

//  Output frame data
Console.WriteLine($"Frame Count: {aseFile.Frames.Count}");
for (int i = 0; i < aseFile.Frames.Count; i++)
{
    Frame frame = aseFile.Frames[i];

    Console.WriteLine
    (
        $"""
            - Frame {i}:
                - Duration: {frame.Duration}
                - Cel Count: {frame.Cels.Count}
        """
    );
}

//  Output layer data
Console.WriteLine($"Layer Count: {aseFile.Layers.Count}");
for (int i = 0; i < aseFile.Layers.Count; i++)
{
    Layer layer = aseFile.Layers[i];

    Console.WriteLine
    (
        $"""
            - Layer {i}:
                - Name: {layer.Name}
                - Type: {layer.GetType()}
                - Visible: {layer.IsVisible}
                - Blend Mode: {layer.BlendMode}
                - Child Level: {layer.ChildLevel}
        """
    );
}

//  Output tag data
Console.WriteLine($"Tag Count: {aseFile.Tags.Count}");
for (int i = 0; i < aseFile.Tags.Count; i++)
{
    Tag tag = aseFile.Tags[i];

    Console.WriteLine
    (
        $"""
            - Tag {i}:
                - Name: {tag.Name}
                - From: {tag.From}
                - To: {tag.To}
                - Loop Direction: {tag.LoopDirection}
        """
    );
}

//  Output slice data
Console.WriteLine($"Slice Count: {aseFile.Slices.Count}");
for (int i = 0; i < aseFile.Slices.Count; i++)
{
    Slice slice = aseFile.Slices[i];

    Console.WriteLine
    (
        $"""
            - Slice {i}:
                - Name: {slice.Name}
                - 9-Patch: {slice.IsNinePatch}
                - Has Pivot: {slice.HasPivot}
                - Total Keys: {slice.Keys.Count}
        """
    );
}

//  Output tileset data
Console.WriteLine($"Tileset Count: {aseFile.Tilesets.Count}");
for (int i = 0; i < aseFile.Tilesets.Count; i++)
{
    Tileset tileset = aseFile.Tilesets[i];

    Console.WriteLine
    (
        $"""
            - Tileset {i}:
                - ID: {tileset.ID}
                - Name: {tileset.Name}
                - Tile Size: {tileset.TileSize}
                - Tile Count: {tileset.TileCount}
        """
    );
}

/*
This code example produces an output similiar to the following

Canvas Size: {Width=50, Height=37}
Frame Count: 3
    - Frame 0:
        - Duration: 175
        - Cel Count: 8
    - Frame 1:
        - Duration: 175
        - Cel Count: 8
    - Frame 2:
        - Duration: 175
        - Cel Count: 8
Layer Count: 3
    - Layer 0:
        - Name: BG
        - Type: AsepriteDotNet.Document.ImageLayer
        - Visible: False
        - Blend Mode: Normal
        - Child Level: 0
    - Layer 1:
        - Name: Platform
        - Type: AsepriteDotNet.Document.ImageLayer
        - Visible: False
        - Blend Mode: Normal
        - Child Level: 0
    - Layer 2:
        - Name: Hero
        - Type: AsepriteDotNet.Document.ImageLayer
        - Visible: True
        - Blend Mode: Normal
        - Child Level: 0
Tag Count: 1
    - Tag 0:
        - Name: idle
        - From: 0
        - To: 2
        - Loop Direction: Forward
Slice Count: 1
    - Slice 0:
        - Name: Slice 1
        - 9-Patch: False
        - Has Pivot: False
        - Total Keys: 10
Tileset Count: 1
    - Tileset 0:
        - ID: 0
        - Name: Forest
        - Tile Size: {Width=32, Height=32}
        - Tile Count: 20

*/
```
