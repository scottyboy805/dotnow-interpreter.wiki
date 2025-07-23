# Roslyn C# 2.0 - Integration with dotnow

This guide covers the setup required for Roslyn C# version 2.0 with dotnow interpreter.

As with Roslyn C# version 1.0, dotnow includes a number of scripts to integrate seamlessly with Roslyn C# 2.0, which is a standalone asset in itself available on the Unity asset store. Integration with this asset will allow you to compile and execute code at runtime on IL2CPP platforms.

## **Import Roslyn 2.0**  
Use the Unity package manager to download and import the latest version of Roslyn C# 2.0 into your project, if it has not already been added.

## **Import dotnow**  
Grab the latest dotnow release or clone the repo, and import the contents into your project if you have not done already. 

## **Enable Roslyn 2.0 Integration**  
Roslyn C# 2.0 no longer requires specific options to be set for various platforms, and not this is all handled automatically. The correct configuration will be used automatically for the detected platform, and any changes made to settings required for the platform will be logged in the console just for information purposes. For example: On WebGL the concurrent compile option is not supported due to a lack of threading support, so this option will be automatically disabled.
It means the only setup required for IL2CPP platforms is simply to enable the integration with dotnow, and then use the `Interpreted` version of the API. Firstly to enable the integrations support you should simply add the following define symbol in the player settings:

```ROSLYNCSHARP_20```

If you want to be able to run the included playground demo on any IL2CPP platform, then you should also add the following define symbols which will simply cause the demo code to use dotnow for execution rather than Mono-Jit:

```DOTNOW```

## Use Dotnow Execution

After following the above steps, dotnow and Roslyn C# 2.0 should be setup and ready to work together to compile and execute code on any IL2CPP platform. The only remaining task is to ensure that you are using dotnow calls when compiling or loading, otherwise you can run into errors or exceptions if you try to use the Mono-Jit API's on an IL2CPP platform, Usually along the lines of: `No AOT code generated for target platform`.

This simply means appending the word `Interpreted` to any Roslyn C# method used for compiling or loading, which will cause dotnow to be used as a runtime backend. For example, the following methods from the Roslyn C# 2.0 API become the following when using dotnow:

```cs
// Create domain for compiling and loading
ScriptDomain domain = new ScriptDomain();

// This method becomes (using Mono-Jit backend)...
domain.CompileAndLoadSource(cSharpSourceString);

// The interpreted version (Using dotnow backend)!
domain.CompileAndLoadSourceInterpreted(cSharpSourceString);
```

The same applies for almost all Compile and Load type API's that Roslyn C# 2.0 provides, however there are one or two helper variants which have not yet been implemented, but there is usually a very close alternative.

###### IMPORTANT - You may need to add an assembly definition reference to `dotnow.Integration` to be able to access the `...Interpreted` collection of API's.


# Troubleshooting

<details>
<summary>
<b>Cannot load assembly using IL2CPP backend!</b>
</summary>

This error indicates that you are trying to use the normal Roslyn C# API on an IL2CPP platform. To fix it simply make sure you are using `CompileAndLoadSourceInterpreted` for example instead of `CompileAndLoadSource`, or the appropriate variant for your use case.
</details>

<details>
<summary>
<b>No AOT code was generated...</b>
</summary>

This error indicates that Unity has performed code stripping of API's that you wish to use from compiled code. If your main project does not use the `Animator` class for example, during IL2CPP building it Unity will not compile the native code for that class. If your compiled code want to use the `Animator` at runtime, then the result is this error because there is simply no code available.
The solution it to configure a suitable `link.xml` file so that you can specify which API's should not be stripped from the game. If in doubt, you can use this [link file](https://github.com/scottyboy805/dotnow-interpreter/blob/master/Assets/link.xml) from dotnow which is a good starting point.

Another possible cause for this error is that you are using generics from compiled code which has some limitations on IL2CPP. In such a case it will usually not be possible to fix this due to limitations, other that using the same generic type instance in your main project (It will force AOT code for that specific generic instance to be generated). 
</details>