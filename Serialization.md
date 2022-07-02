## About:
`Serialization` is a namespace used for any class or struct that's functionality is primarily focused on serializing data to JSON or any other format for storage. 

## Classes:
[SerializableVectorStructs](https://github.com/HunAndBun/ArrowUtilities/wiki/(Struct)-SerializableVectorStructs)<sup>1</sup> - A series of structs that act as storage media for UnityEngine's Vector family of structs.
<br/>[SerializableVectorHelpers](https://github.com/HunAndBun/ArrowUtilities/wiki/(Class)-SerializableVectorHelpers) - A class focused on extension methods for Serializable Vectors.

<sup>1</sup><sub>Technically incorrect to list this under classes. It is it's own .cs file, but technically contains no classes.</sub>

## Notes:
1. Arrow Utilities currently has no integrated serialization methodology. The included functionality is intended to work ***alongside*** serialization libraries such as [Newtonsoft's JSON.NET](https://www.newtonsoft.com/json) that throw errors when working with certain data such as UnityEngine's Vector family of structs due to self-referencing, etc. 