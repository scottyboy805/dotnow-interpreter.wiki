The StackData structure is a key part of the dotnow interpreter and is used throughout to represent a primitive or object value along with type identifier information. dotnow supports the following primitive types which can all be stored or retrieved via a StackData structure:

Int8 (sbyte), UInt8 (byte), Int16 (short), UInt16 (ushort), Int32 (int), UInt32 (uint), Int64 (long), UInt64 (ulong), Single (float), Double (double), Ref (System.Object)

The following C# code shows how you can store each of the supported types into a given StackData struct:

```cs
StackData data = default;

// sbyte example
sbyte val8 = 45;
data.Primitive.Int8 = val8;          // Store the value
data.type = ObjectType.Int8;         // The type must also be provided

// byte example
byte valU8 = 255;
data.Primitive.Int8 = (sbyte)valU8;  // Store the value - must cast to signed
data.type = ObjectType.UInt8;        // The type must also be provided

// short example
short val16 = 1234;
data.Primitive.Int16 = val16;        // Store the value
data.type = ObjectType.Int16;        // The type must also be provided

// ushort example
short valU16 = 12345;
data.Primitive.Int16 = (short)valU16;// Store the value - must cast to signed
data.type = ObjectType.UInt16;       // The type must also be provided

// int example
int val32 = 66666;
data.Primitive.Int32 = val32;        // Store the value
data.type = ObjectType.Int32;        // The type must also be provided

// uint example
uint valU32 = 99999;
data.Primitive.Int32 = (int)valU32;  // Store the value - must cast to signed
data.type = ObjectType.UInt32;       // The type must also be provided

// long example
long val64 = 66666;
data.Primitive.Int64 = val64;        // Store the value
data.type = ObjectType.Int64;        // The type must also be provided

// ulong example
ulong valU64 = 99999;
data.Primitive.Int64 = (long)valU64; // Store the value - must cast to signed
data.type = ObjectType.UInt64;       // The type must also be provided

// float example
float valF = 123.456f;
data.Primitive.Single = valF;        // Store the value
data.type = ObjectType.Single;        // The type must also be provided

// double example
double valD = 200.4009d;
data.Primitive.Double= valD;         // Store the value - must cast to signed
data.type = ObjectType.Double;       // The type must also be provided

// object example
object obj = "Hello World;
data.refValue = obj;                 // Assign to the reference value rather than primitive
data.type = ObjectType.Ref;          // Set type to reference
```

Note that there are also additional ObjectTypes of `RefBoxed` and `ByRef` which should not be used directly and are only intended for internal use. 
There are also additional helper methods for for reading and writing values to and from a StackData struct, but in most cases it will be faster to write the data and type direct is possible. An example of such helper methods:

```cs
StackData data = default;

// Load an int value into `data`
StackData.AllocTypedSlow(ref data, typeof(int), 123);    // Load values an a 32bit in, as the name suggests this is not most performant.
StackData.AllocTyped(ref data, TypeCode.Int32, 123);     // A much quicker alternative if the TypeCode is known
```

Reading a value from a StackData struct is much the same as writing so I will not list all examples, but here are some examples of extracting certain values. Ideally the type stored within the StackData struct would be known at compile time, which will be the case if you are implementing direct call bindings (you will know the method declaring type and argument types ahead of time), otherwise you can check the value contained via the `type` property:

```cs
StackData data = ...

// Int32 example
Debug.Log(data.Primitive.Int32);

// ULong example
Debug.Log((ulong)data.Primitive.Int64);    // We must cast back to unsigned values

// Object example (UnityEngine.Transform)
Transform t = (Transform)data.refValue);

// Unknown type example
switch(date.type)
{
    case ObjectType.Int16: Debug.Log("short"); break;
    case ObjectType.Single: Debug.Log("float"); break;
    case ObjectType.Ref: Debug.Log(data.refValue != null ? data.refValue.GetType() : "null"); break;
    // etc.
}
```

Again for best performance it is recommended to read the values directly as shown above, but there are also helper methods for extracting data as a specified type, for example:

```cs
StackData data = ...

// Int example
int myInt = (int)data.UnboxAsTypeSlow(typeof(int));   // Get value as integer - not most performant
myInt = (int)data.UnboxAsType(TypeCode.Int32);        // Much more performant if type code is known ahead of time
```