Delegates are currently in a WIP state as they have been tricky to support due to the AOT restrictions required to run on IL2CPP. Since the current state of delegates is partially supported, the following section will outline which types of delegates are supported and which are not.

# Custom Delegates
For the moment, custom delegates are not supported although they may work in certain cases and there is a proof of concept tested which indicates that it should be possible to support in a similar way as Action or Func. That will come from future work though so for the moment delegates like the following may work in certain situations such as non-interop (Pure interpreted) and maybe a few other cases, but you should stick to `System.Action` or `System.Func` if possible for much better delegate support:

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

Note that only Action(T) was covered but these same results should apply when using actions with multiple parameters (up to a limit of 3) such as Action(T0, T1) and Action(T0, T1, T2). 

# Func Delegates
The following table shows which generic `System.Func(T)` delegates are supported and with which generic type parameters:

_**Primitive** used as a generic argument in this table indicates a built-in value type such as Int32, Float, Byte, etc. (Not references types like String)_

| Domain | Delegate Type | Generic Parameters | Supported? | Remarks |
| ------ | ------------- | ------------------ | ---------- | ------- |
| Interpreted Only | Func(T) | Return: Primitive | Yes | |
| Interpreted Only | Func(T) | Return: String | Yes | |
| Interpreted only | Func(T) | Return: Object (Boxed Primitive) | Yes | Primitive such as int stored as object |
| Interpreted Only | Func(T) | Return: Object (Interop Class) | Yes | Using class definied in interop assembly returned via delegate |
| Interpreted Only | Func(T) | Return: ValueType (Interop Struct) | Yes | Using struct defined in interop assembly returned via delegate |
| Interpreted Only | Func(T0, T1) | Return: Primitive, Primitive | Yes | |
| Interpreted Only | Func(T0, T1) | Return: String, String | Yes | |
| Interpreted Only | Func(T0, T1) | Return: String, Primitive | Yes | |
| Interpreted Only | Func(T0, T1) | Return: Object (Interop Class), Primitive | Yes | Using class definied in interop assembly returned via delegate with primitive argument |
| Interpreted Only | Func(T0, T1) | Return: ValueType (Interop Struct) | Yes | Using struct defined in interop assembly returned via delegate with primitive argument |

Note that only some combinations of Func(T) and Func(T0, T1) were covered but these same results should apply when using Func with multiple parameters (up to a limit of 2, plus one return value = 3 generic parameters) such as Func(T0, T1, T2). 


_Additional Info: There may be some edge cases or mixed cases not covered by these tests. In such a case it is best to open an issue with a small repro project so that the issue can either be fixed or the table can be updated to reflect the result if no immediate fix can be implemented easily._