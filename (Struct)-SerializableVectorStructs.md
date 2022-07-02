## About:
`SerializableVectorStructs` is a .cs file containing a series of structs that act as storage media for UnityEngine's Vector family of structs. If you've ever attempted to construct save data in Unity using JSON serialization, such as [Newtonsoft's JSON.NET](https://www.newtonsoft.com/json), you may have run into this issue:
<br/>The code:
<br/>![FVwBySiXoAEaJ52 (1)](https://user-images.githubusercontent.com/26573464/176995850-2e41a82c-aa1c-4f41-82ea-339a9f938dd9.png)
<br/>The result:
<br/>![FVwBaL6XoAAeiRF (1)](https://user-images.githubusercontent.com/26573464/176995714-2baa20aa-8596-4592-b498-1ba251c4a778.png)
This isn't ideal for obvious reasons: Location data for characters, enemies, structures, etc. is important for recreating a game's state on load. Though a custom solution to this issue isn't exactly difficult to make, the version included in Arrow Utilities is straightforward, purpose-built, and ready to use.

## Structs:
Each of the UnityEngine Vector structs has a serializable version implemented for ease-of-use. The following is a list of Vector structs and their implemented counterparts. All of these are designed to mimic their original counterparts in construction to keep the experience seamless.
- Vector2 
  - Vector2Serializable
- Vector3 
  - Vector3Serializable
- Vector2Int 
  - Vector2IntSerializable
- Vector3Int 
  - Vector3IntSerializable
- Vector4 
  - Vector4Serializable

## Usage:
These structs were built with the intent of making the process extremely smooth and self-documenting. 

Prior to your serialization code, simply do the following:
```csharp
_myVector = new Vector2(1f, 2f);
var mySerializableVector = myVector.ToSerializable();
```
That's it! This extension method is implemented on top of every vector struct [listed above](#Structs). For more information on these methods, see [SerializableVectorHelpers](https://github.com/HunAndBun/ArrowUtilities/wiki/(Class)-SerializableVectorHelpers). 

Now you're ready to serialize. The following example code is utilizing [Newtonsoft's JSON.NET](https://www.newtonsoft.com/json) for simplicity.
```csharp
//Carrying over the 'mySerializableVector' variable from the previous demonstration.
var serialized = JsonConvert.SerializeObject(mySerializableVector);
```
The string stored in `serialized` [can now be written to a file](https://docs.microsoft.com/en-us/dotnet/standard/io/how-to-write-text-to-a-file), or used however you otherwise please. The string should read `{"x":1.0,"y":2.0}`, based on the Vector2 we established earlier. 

Next, we'll get our original vector back. Luckily, this is just as easy. Again, we're utilizing [Newtonsoft's JSON.NET](https://www.newtonsoft.com/json) since it's a much smoother experience than the built-in serialization. Highly recommend. 
```csharp
var deserialized = JsonConvert.DeserializeObject<Vector2Serializable>(mySerializableVector);
_myVector = deserialized.ToVector2();
```
There's nothing more to it. `_myVector` should now contain precisely the same data it did before.

## Notes:
1. It's important to note that it was an intentional decision NOT to include casting option for these structs. Their conversion methods are in place as a way to ensure the user doesn't continue using the serializable form within business logic. The moment serialization is no longer the focus of your code, the `.ToVector()` conversion should be performed once, and stored in a variable. If an implicit cast were included, it would be easy to inefficiently instantiate a UnityEngine Vector over and over, even by accident. Hopefully the need to type `.ToVector()` is enough to alert most of this inefficiency. 
2. Every struct [listed above](#Structs) has specified constructors, allowing you to build them `new` from individual components, or from existing vectors, *including the wrong ones if you're okay with the subsequent data loss. (e.g. `new Vector2Serializable(myVector3) //drops the 'z' component`)* 
