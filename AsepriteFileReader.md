# AsepriteFileReader Class (AsepriteDotNet.IO)

## Definition
<small>Namespace: `AsepriteDotNet.IO`</small>
<small>Assembly: AsepriteDotNet.dll</small>

The `AsepriteFileReader` class is responsible for importing an Aseprite (.ase/.aseprite) file.  It provides a single method `AsepriteFilereader.ReadFile(string)` for doing this.

This class cannot be inherited

```csharp
public sealed class AsepriteFileReader
```
<small>Inheritance: `Object` → `AsepriteFileReader`</small>

## Examples
The following example demonstrates using the `AsepriteFileReader` to import an Aseprite file from disk

```csharp
using AsepriteDotNet.IO;
using AsepriteDotNet.Document;

string fileName = "image.aseprite";

AsepriteFile aseFile = AsepriteFileReader.ReadFile(fileName);
```

## Methods
| Signature | Description |
| --- | --- |
| `ReadFile(String)` | Reads an Aseprite (.ase/.aseprite) file from the given path |