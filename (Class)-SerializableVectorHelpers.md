## About: 
SerializableVectorHelpers is a static class focused on extension methods for Vectors. It encompasses one extension method for every type of UnityEngine Vector, allowing for seamless transitioning to their [serializable vector counterparts as detailed in SerializableVectorStructs.](https://github.com/HunAndBun/ArrowUtilities/wiki/(Struct)-SerializableVectorStructs). 

## Usage:
For a more detailed breakdown of the serialization process, [see SerializableVectorStructs](https://github.com/HunAndBun/ArrowUtilities/wiki/(Struct)-SerializableVectorStructs).
```csharp
//Make a vector
var myVec2 = new Vector2(1f, 2f);
//Utilize extension method to get the serializable version!
var mySerializableVec = myVec2.ToSerializable(); 
```
All UnityEngine Vector types share this same extension method name, `.ToSerializable()` and will return the serializable version using the constructor from the serializable struct. For that reason, the following is true:
```csharp
//This expression...
var mySerializableVec = myVec2.ToSerializable();
//Is precisely the same as typing...
var mySerializableVec = new Vector2Serializable(myVec2);
``` 
## Notes:
1. The reverse version of these methods, `.ToVector2`, `.ToVector3Int`, etc., are not listed here as they are a function of the Serializable structs, not extension, or "helper" methods. That being said, they work identically.
2. Given these values methods are an extension on the Vector structs as a whole, it's possible to call them in-line with the constructor. Consider the following: `mySerializable = new Vector2(1f,2f).ToSerializable();`. Though this is possible, and may be helpful if you want to store a 2D character's position without wasting space on a `z` coordinate, it may be more desirable to use the serializable constructor to begin with. `mySerializable = new Vector2Serializable(myVec3)` will automatically ditch the `z` value AND prepare your data for serialization. It's very slightly more efficient, as you're not calling two constructors at once. 
3. This page should not be consulted by itself, as it only explains a minor portion of the serialization process. [If you'd like a FULL WALKTHROUGH of using these methods and structs, check the SerializableVectorStructs page](https://github.com/HunAndBun/ArrowUtilities/wiki/(Struct)-SerializableVectorStructs).