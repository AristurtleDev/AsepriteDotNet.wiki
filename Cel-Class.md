## Definition
<sub>Namespace: `AsepriteDotNet.Document`</sub><br/>
<sub>Assembly: AsepriteDotNet.dll</sub><br/>
<br/>

The `Cel` class is an abstract class that represents a single frame cel in an Aseprite image.

## Syntax
```csharp
public abstract class Cel : IUserData
```
<sub>Inheritance: `Object` → `Cel`</sub><br/>
<sub>Derived: [`ImageCel`](ImageCel-Class), [`LinkedCel`](LinkedCel-Class), [`TilemapCel`](TilemapCel-Class)</sub><br/>
<sub>Implements: [`IUserData`](IUserData-Interface)</sub><br/>
<br/>

## Properties
```csharp
public Layer { get; }
public Point Position { get; }
public int Opacity { get; }
public UserData UserData { get; set; }
```

| Name   | Type | Summary |
| -----------| ---- |------------ |
| `Layer`    | [`Layer`](Layer-Class) | Gets the [`Layer`](Layer-Class) that this [`Cel`](Cel-Class) is on |
| `Position` | [`Point`](https://learn.microsoft.com/en-us/dotnet/api/system.drawing.point?view=net-7.0) | Gets the top-left coordinate position of this [`Cel`](Cel-Class) relative to the bounds of the sprite. |
| `Opacity`  | [`int`](https://learn.microsoft.com/en-us/dotnet/api/system.int32?view=net-7.0) | Gets the opacity level of this [`Cel`](Cel-Class) |
| `UserData` | [`UserData`](UserData-Class) | Get or Sets the [`UserData`](UserData-Class) for this [`Cel`](Cel-Class)` |
