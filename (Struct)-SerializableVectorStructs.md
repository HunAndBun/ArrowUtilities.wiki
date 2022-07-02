## About:
`SerializableVectorStructs` is a .cs file containing a series of structs that act as storage media for UnityEngine's Vector family of structs. If you've ever attempted to construct save data in Unity using JSON serialization, such as [Newtonsoft's JSON.NET](https://www.newtonsoft.com/json), you may have run into this issue:
<br/>The code:
<br/>![FVwBySiXoAEaJ52 (1)](https://user-images.githubusercontent.com/26573464/176995850-2e41a82c-aa1c-4f41-82ea-339a9f938dd9.png)
<br/>The result:
<br/>![FVwBaL6XoAAeiRF (1)](https://user-images.githubusercontent.com/26573464/176995714-2baa20aa-8596-4592-b498-1ba251c4a778.png)
This isn't ideal for obvious reasons: Location data for characters, enemies, structures, etc. is important for recreating a game's state on load. Though a custom solution to this issue isn't exactly difficult to make, the version included in Arrow Utilities is straightforward, purpose-built, and ready to use.

## Structs
Each of the UnityEngine Vector structs has a serializable version implemented for ease-of-use. The following is a list of Vector structs and their implemented counterparts.
- Vector2 -> Vector2Serializable
- Vector2 -> Vector2Serializable


