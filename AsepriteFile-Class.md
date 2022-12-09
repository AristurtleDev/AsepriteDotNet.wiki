## Definition
<sub>Namespace: `AsepriteDotNet.Document`</sub><br/>
<sub>Assembly: AsepriteDotNet.dll</sub><br/>
<br/>

The `AsepriteFile` class represents the contents of an aserpite file. It provides access to the sprite's size, color depth, frames, layers, tags, slices, tilesets, and warnings.

*This class cannot be inherited*

## Syntax
```csharp
public sealed class AsepriteFIle
```
<sub>Inheritance: `Object` → `AsepriteFile`</sub><br/>
<br/>

## Properties
| Property | Description |
| -------- | ----------- |
| Size | Gets the width and height, in pixels, of the sprite in this `AsepriteFile`.
| ColorDepth | Gets the `ColorDepth` (bits per pixel) used by this `AsepriteFile`.
| Frames | Gets a read-only collection of all `Frame` elements for this `AsepriteFile`.
| Layers | Gets a read-only collection of all `Layer` elements for this `AsepriteFile`.
| Tags | Gets a read-only collection of all `Tag` elements for this `AsepriteFile`.
| Slices | Gets a read-only collection of all `Slice` elements for this `AsepriteFile`.
| Tilesets | Gets a read-only collection of all `Tileset` elements for this `AsepriteFile`.
| Warnings | Gets a read-only collection of all warnings that were procduced while importing this `AsepriteFile`.
| Palette |	Gets the `Palette` for this `AsepriteFile`.


## Methods
| Signature | Description |
| --- | --- |
| `FlattenFrame(int, bool)` | Flattens the `Frame` at the specified `index` by blending each `Cel` in the `Frame`, starting with the top most `Cel` and blending down.  The result is a new `Array` of `Color` elements representing the final flattened image of the `Frame` |
| `FlattenFrame(Frame, bool)` | Flattens the specified `Frame` by blending each `Cel` in the `Frame`, starting with the top most `Cel` and blending down.  The result is an `Array` of `Color` elements representing the final flattened image of the `Frame` |
| `ToAsepritesheet(SpritesheetOptions)` | Creates a new `Asepritesheet` class instance from the data within this `AsepriteFile` |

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