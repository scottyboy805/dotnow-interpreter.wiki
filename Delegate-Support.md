Delegates are currently in a WIP state as they have been tricky to support due to the AOT restrictions required to support IL2CPP. Since the current state of deleghates is partially supported, the following section will outline which types of delegates are supported and which are not.

# Custom Delegates
For the moment, custom delegates are not supported although there is a proof of concept tested which indicates that it should be possible to support. That will come from future work though so for the moment delegates like the following will not work and you should stick to `System.Action` or `System.Func` if possible:

```cs
public delegate string ExampleDelegate(int value);
```

# Action Delegates
The following table shows which generic `System.Action` delegates are supported and with which generic type parameters:

_**Primitive** used as a generic argument in this table indicates a built-in value type such as Int32, Float, Byte, etc. (Not references types like String)_

| Domain | Delegate Type | Generic Parameters | Supported? | Remarks |
| ------ | ------------- | ------------------ | ---------- | ------- |
| Interpreted Only | Action | N/A | Yes | |
| Interpreted Only | Action(T) | Primitive | Yes | Values such as int, float, etc. |
| Interpreted Only | Action(T) | String | Yes | | 
| Interpreted Only | Action(T) | Object (Boxed Primitive) | Yes | Primitive such as int stored as object |
| Interpreted Only | Action(T) | Object (Interpreted class) | Yes | Using class defined as part of interpreted code |
| Interpreted Only | Action(T) | ValueType (Interpreted Struct) | **No** | causes InvalidOperationException |
| Interpreted Only | Action(T) | Object (Interop class) | Yes | Using interop type such as System.Tuple |
| Interpreted Only | Action(T) | ValueType (Interop Struct) | Yes | Using interop struct such as System.Collections.Generic.KeyValuePair |
| Interpreted code invoking interop Action | Action | N/A | Yes | |
| Interpreted code invoking interop Action | Action(T) | Primitive | Yes | |
| Interpreted code invoking interop action | Action(T) | String | Yes | |
| Interpreted code invoking interop action | Action(T) | Object (Boxed Primitive) | Yes | Primitive such as int stored as object |
| Interpreted code invoking interop action | Action(T) | Object (Interop Class) | Yes | Using interop type such as System.Tuple to invoke action targeting interop method |
| interpreted code invoking interop action | Action(T) | ValueType (Interop Struct) | Yes | Using interop struct such as System.Collections.Generic.KeyValuePair to invoke action targeting interop method |