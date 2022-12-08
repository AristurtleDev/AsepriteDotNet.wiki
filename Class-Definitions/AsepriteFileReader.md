# AsepriteFileReader Class (AsepriteDotNet.IO)

## Definition
<sub>Namespace: `AsepriteDotNet.IO`</sub><br/>
<sub>Assembly: AsepriteDotNet.dll</sub><br/>
<br/>

The `AsepriteFileReader` class is responsible for importing an Aseprite (.ase/.aseprite) file.  It provides a single method `AsepriteFilereader.ReadFile(string)` for doing this.

*This class cannot be inherited*

```csharp
public sealed class AsepriteFileReader
```
<sub>Inheritance: `Object` → `AsepriteFileReader`</sub><br/>
<br/>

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
| `ReadFile(String)` | Reads an Aseprite (.ase/.aseprite) file from the given path. |