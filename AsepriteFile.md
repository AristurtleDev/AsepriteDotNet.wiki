# AsepriteFile Class (AsepriteDotNet.Document)

## Definition
<sub>Namespace: `AsepriteDotNet.Document`</sub><br/>
<sub>Assembly: AsepriteDotNet.dll</sub><br/>
<br/>

The `AsepriteFile` class represents the imported Aseprite (.ase/.aseprite) file.  It contains various read-only properties that hold the data that was imported.  Once an instance has been created from importing a file, you can generate the pixel data for a single frame using the `FlattenFrame(int, bool)` or `FlattenFrame(Frame, bool)` methods. Alternativly, you can convert the file into an `Asepritesheet` instance using the `ToAsepritesheet()` method.

*This class cannot be inherited*

```csharp
public sealed class AsepriteFIle
```
<sub>Inheritance: `Object` → `AsepriteFile`</sub><br/>
<br/>

## Examples
The following example demonstrates creating an instance of the `AsepriteFile` class using  the `AsepriteFileReader` to import an Aseprite file from disk, then outputting the imported information to a console window.

```csharp
using AsepriteDotNet.IO;
using AsepriteDotNet.Document;

//  For the purpose of this example, the image.Aseprite file is an Aseprite file
//  where the canvas is 32x32 and contains 2 layers named "Layer1" and "Layer2",
//  and 3 frames.
string fileName = "image.aseprite";

AsepriteFile aseFile = AsepriteFileReader.ReadFile(fileName);

Console.WriteLine
(
    $"""
    Canvas Size: {aseFile.Size}
    Frame Count: {aseFile.Frames.Count}
    Layer Count: {aseFile.Layers.Count}
    Layers: [{string.Join(", ", aseFile.Layers.Select(l => l.Name))}]
    """
);

/*
This code example produces the following output in the console window

Canvas Size: {Width=32, Height=32}
Frame Count: 3
Layer Count: 2
Layers: [Layer1, Layer2]

*/
```

The following example demonstrates using the `FlattenFrame(int, bool)` and `FlattenFrame(Frame, bool)` methods.

```csharp
using System.Drawing;
using AsepriteDotNet.IO;
using AsepriteDotNet.Document;

//  For the purpose of this example, the image.Aseprite file is an Aseprite file
//  where the canvas is 32x32 and contains 2 layers named "Layer1" and "Layer2",
//  and 3 frames.
string fileName = "image.aseprite";

AsepriteFile aseFile = AsepriteFileReader.ReadFile(fileName);

//  Get the pixels of the first frame using the index of the frame
Color[] firstFramePixels = aseFile.FlattenFrame(0, onlyVisibleLayers: true);

Console.WriteLine($"First frame pixel count: {firstFramePixels.Length}");


//  Get the pixels of the second frame using the frame as a reference
Frame secondFrame = aseFile.Frames[1];
Color[] secondFramePixels = aseFile.FlattenFrame(secondFrame, onlyVisibleLayers: true);

Console.WriteLine($"Second frame pixel count: {secondFramePixels.Length}");

/*
This code example produces the following output in the console window

First frame pixel count: 1024
Second frame pixel count: 1024

*/
```

The following example demonstrates creating an `Asepritesheet` instance from the `AsepriteFile` using the `ToAsepritesheet(SpritesheetOptions)` method

```csharp
using System.Drawing;
using AsepriteDotNet.IO;
using AsepriteDotNet.Document;

//  For the purpose of this example, the image.Aseprite file is an Aseprite file
//  where the canvas is 32x32 and contains 2 Frams with 1 Tag
string fileName = "image.aseprite";

AsepriteFile aseFile = AsepriteFileReader.ReadFile(fileName);

//  Define the SpritesheetOptions to use when creating the Asepritesheet
SpritesheetOptions options = new()
{
    OnlyVisibleLayers = true,
    MergeDuplicates = true,
    PackingMethod = SpritesheetPackingMethod.SquarePacked
};

//  Create the Asepritesheet instance
AsepriteSheet aseSheet = aseFile.ToAsepritesheet(options);

Console.WriteLine
(
    $"""
    Spritesheet Size: {aseSheet.Size}
    Frame Count:      {aseSheet.Frames.Count}
    Animation Count:  {aseSheet.Animations.Count}
    Pixel Count:      {aseSheet.Pixels.Count}
    """
);

/*
This code example produces the following output in the console window

Spritesheet Size: {Width=64, Height=32}
Frame Count:      2
Animation Count:  1
Pixel Count:      2048

*/
```

## Methods
| Signature | Description |
| --- | --- |
| `FlattenFrame(int, bool)` | Flattens the `Frame` at the specified `index` by blending each `Cel` in the `Frame`, starting with the top most `Cel` and blending down.  The result is a new `Array` of `Color` elements representing the final flattened image of the `Frame` |
| `FlattenFrame(Frame, bool)` | Flattens the specified `Frame` by blending each `Cel` in the `Frame`, starting with the top most `Cel` and blending down.  The result is an `Array` of `Color` elements representing the final flattened image of the `Frame` |
| `ToAsepritesheet(SpritesheetOptions)` | Creates a new `Asepritesheet` class instance from the data within this `AsepriteFile` |