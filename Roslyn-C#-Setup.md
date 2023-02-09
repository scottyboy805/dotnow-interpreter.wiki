This short guide will walk you through the necessary setup required for [Roslyn C# - Runtime Compiler](https://assetstore.unity.com/packages/tools/integration/roslyn-c-runtime-compiler-142753) and dotnow interpreter to work together at runtime on IL2CPP platforms. Once completed, you will be able to run the Roslyn C# demo game on WebGL or other IL2CPP platforms, where the gameplay involves writing C# code to navigate a mouse through a maze.

With thanks to **Dustin_00** for creating this setup guide


***


1) Install Unity. The dotnow project is targeting Unity 2020.1 currently, but newer Unity versions can be used too if required. Go to https://unity3d.com/get-unity/download/archive click on `Unity 2020.x`, scroll to the bottom and download Unity `2020.1.0`.
2) Grab the latest dotnow-interpreter from git and open up the project in Unity Editor Version 2020.1.0f1. Alternatively you can import the latest release .unitypackage from the [releases section](https://github.com/scottyboy805/dotnow-interpreter/releases).
3) Import [Roslyn C#](https://assetstore.unity.com/packages/tools/integration/roslyn-c-runtime-compiler-142753) into your dotnow-interpreter project via `Package Manager > My Assets`.
4) Setup Player Settings:
	1) File > Build Settings... > Player Settings... > Under Other Settings
		1) Scripting Backend: IL2CPP
		2) Scripting Define Symbols: (delete any other content and add) `ROSLYNCSHARP`
5) Setup Roslyn C# settings for IL2CPP platforms:
	1) Tools > Roslyn C# > Settings
		1) [Compiler] Allow Concurrent Compile: Ensure **DISABLED** - Important to prevent freezing issue on platforms such as WebGL
		2) [Compiler] Generate in Memory: Ensure **ENABLED** - Important to prevent IO issues on platforms such as Android or WebGL
		3) [Compiler] Generate Symbols: Recommended **DISABLED**
		4) Other settings can be set however required for your project and should cause no issues.
6) _(Should be resolved in newer versions of Roslyn C#)_ In `Assets\RoslynCSharp\Examples`, select `RoslynCSharp.Examples`. If Inspector is showing error, open the file in your editor and delete out the platforms you don't have installed (I deleted the Linux and Mac stuff). Unity should now be happy.
	1) Inspector > Assembly Definition References needs to have:
		1) RoslynCSharp
		2) RoslynCSharp.Compiler
		3) dotnow
		4) dotnow.Integration
7) In `Assets\RoslynCSharp` Right-click `AssemblyReferences`  > Create > Roslyn C# > Assembly Reference Asset.
	1) Name it RoslynCSharp.Examples
	2) In the Inspector, click `[Select Loaded Assembly]`, select `RoslynCSharp.Examples`
8) In `RoslynCSharp\Examples` open the EscapeTheMazeExample scene
	3) In the Hierarchy, click on MazeCrawler
	4) In the Inspector, expand Assembly References to 7
	5) Increment the counter and add mscorlib, so you likely see:
		1) netstandard
		2) System
		3) System.Core
		4) UnityEngine.CoreModule
		5) RoslynCSharp
		6) RoslynCSharp.Examples
		7) mscorlib
			1) Add any other references you need for run-time go here instead of using the Tools > Roslyn C# > Settings references section
9) Remove all the default assembly references from the Roslyn C# compiler settings (to avoid errors caused by referencing assemblies by location)
	1) Tools > Roslyn C# > Settings
	2) Delete all references (Under `References` list view)
10) In `RoslynCSharp\Examples\Scripts` add a new  `MazeCrawlerProxy.cs` class, and put the `MazeCrawlerProxy.cs` code listed below in it
11) In `Assets\RoslynCSharp\Examples\Scrips` open `MazeCrawlerExmaple.cs` and change `CompileAndLoadMainSource` to `CompileAndLoadMainSourceInterpreted` 
12) Want to make your Build Dev debugging a little easier? Then continue:
	1) In the Hierarchy, right-click > Create empty > name it Logger
		1) Add a new script file to it and name that script Logger.
			1) Replace the generated code with the `Logger.cs` code below
13) Open `Asset\Examples\CodeTemplates` and edit MazeCrawlerSolution.txt
	1) Jump to the end of the file, and right before the `return moveDirection;` line, add: `Debug.Log($"script picks: {moveDirection}");`
14) Open File > Build Settings...
	1) Click `[Add open scene]` and in the scene list, check it and uncheck SnakeGame
	2) `[Build]` the app
15) Run the app when building is complete
	1) Edit the script, click on `[Example Script]`, close the window, click play
16) Open `Game Log.txt` and see something like:

	9/18/2022 10:41:33 AM
	App Started
	Assembly '513b067a-0cdf-46ae-af63-eec778026417, Version=0.0.0.0, Culture=neutral, PublicKeyToken=null' has passed code security verification
	script picks: 0
	script picks: 0
	script picks: 0
	script picks: 0
	script picks: 3
	script picks: 0
	script picks: 0
	script picks: 0
	script picks: 3
	script picks: 3
	script picks: 2
	script picks: 2
	script picks: 1


`MazeCrawlerProxy.cs`
```C#
using UnityEngine;
using dotnow;

namespace RoslynCSharp.Example
{
	[dotnow.CLRProxyBinding(typeof(MazeCrawler))]
	public class MazeCrawlerProxy : MazeCrawler, dotnow.Interop.ICLRProxy
	{
		dotnow.AppDomain domain;
		dotnow.CLRInstance instance;
		public CLRInstance Instance => instance;

		public void InitializeProxy(dotnow.AppDomain domain, dotnow.CLRInstance instance)
		{
			this.domain = domain;
			this.instance = instance;
		}

		System.Reflection.MethodInfo decideDirectionMethod = null;

		public override MazeDirection DecideDirection(Vector2Int position, 
			bool canMoveLeft, bool canMoveRight, bool canMoveUp, bool canMoveDown)
		{
			if (decideDirectionMethod == null)
				decideDirectionMethod = instance.Type.GetMethod(nameof(DecideDirection),
					System.Reflection.BindingFlags.Instance | System.Reflection.BindingFlags.Public |
					System.Reflection.BindingFlags.DeclaredOnly);

			return (MazeDirection)decideDirectionMethod.Invoke(instance,
				new object[] { position, canMoveLeft, canMoveRight, canMoveUp, canMoveDown });
		}
	}
}
```

`Logger.cs`
```C#
using System;
using System.IO;
using UnityEngine;

namespace dotnow.Examples
{
	public class Logger : MonoBehaviour
	{
		private static string _appStartedMessage = "App Started";

		private static string
			_path = $@"{Directory.GetCurrentDirectory()}\Game Log.txt";

		[RuntimeInitializeOnLoadMethod]
		static void OnRuntimeInitializeOnLoadMethod()
		{
			ClearLog(); // prevent log from growing to infinity -- but know each time you launch the app, you delete your old log
			Log(_appStartedMessage, string.Empty, LogType.Log);
		}

		private void Start()
		{
			Application.logMessageReceived -= Log; // prevent accidental doubling
			Application.logMessageReceived += Log;
		}

		// These are over-kill unless you are into enable/disabling random hierarchy root items:
		// void OnEnable()
		// {
		// 	Application.logMessageReceived -= Log; // prevent accidental doubling
		// 	Application.logMessageReceived += Log;
		// }
		//
		// void OnDisable()
		// {
		// 	Application.logMessageReceived -= Log;
		// }

		private static void ClearLog()
		{
			File.Delete(_path);
			File.AppendAllText(_path, $"{DateTime.Now}\n");
		}

		public static void Log(string logString, string stackTrace, LogType type)
		{
			try
			{
				if (type == LogType.Error || type == LogType.Exception)
				{
					File.AppendAllText(_path, $"{logString}\n{stackTrace}\n");
					return;
				}

				File.AppendAllText(_path, $"{logString}\n");
			}
			catch
			{
				// GOOD LUCK!
			}
		}
	}
}
```