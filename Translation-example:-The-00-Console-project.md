# Getting set up
To begin make sure you have the 00-Console folder somewhere nice. The very first thing you want to do, is to get rid of the _.tcs_ files in there, you are gonna write much nicer C# files instead!

We use a project just like the **SampleGame** project to get started. In the _EntryPoint_ we add a call to a new static method "StartConsoleProject".

At the very top of this function, we add the following lines:
```C#
// Mandatory initialization, since these can't be set based on the non-existant main.cs
Engine.SetMainDotCsDir("path\\to\\00-console");
Engine.SetCurrentDirectory("path\\to\\00-console");
```

From this point, translating the TorqueScript is simple.
```C
// Set log mode.
setLogMode(2);

// Set profiler.
//profilerEnable( true );

// Controls whether the execution or script files or compiled DSOs are echoed to the console or not.
// Being able to turn this off means far less spam in the console during typical development.
setScriptExecEcho( false );

// Controls whether all script execution is traced (echoed) to the console or not.
trace( false );

// Sets whether to ignore compiled TorqueScript files (DSOs) or not.
$Scripts::ignoreDSOs = true;

// The name of the company. Used to form the path to save preferences. Defaults to GarageGames
// if not specified.
// The name of the game. Used to form the path to save preferences. Defaults to C++ engine define TORQUE_GAME_NAME
// if not specified.
// Appending version string to avoid conflicts with existing versions and other versions.
setCompanyAndProduct("GarageGames", "Torque6" );

// Set module database information echo.
ModuleDatabase.EchoInfo = false;

// Set asset database information echo.
AssetDatabase.EchoInfo = false;

// Set the asset manager to ignore any auto-unload assets.
// This cases assets to stay in memory unless assets are purged.
AssetDatabase.IgnoreAutoUnload = true;

// Scan modules.
ModuleDatabase.scanModules( "modules" );

// Scan shared modules
ModuleDatabase.scanModules( "../shared-modules" );

// Load AppCore module.
ModuleDatabase.LoadExplicit( "AppCore" );
ModuleDatabase.LoadExplicit( "NetworkCore" );

// Load the modules needed for this example
ModuleDatabase.LoadExplicit( "Console" );
ModuleDatabase.LoadExplicit( "GUIExample" );
ModuleDatabase.LoadExplicit( "SysGUIExample" );
```

Becomes:
```C#
// Set log mode.
Console.SetLogMode(1);

// Set profiler.
//Profiler.Enable(true);

// Controls whether the execution of script files or compiled DSOs are echoed to the console or not.
// Being able to turn this off means far less spam in the console during typical development.
Script.SetScriptExecEcho(false);


// Controls whether all script execution is traced (echoed) to the console or not.
Script.Trace(false);

// Sets whether to ignore compiled TorqueScript files (DSOs) or not.
Globals.SetBool("Scripts::ignoreDSOs", true);

// The name of the company. Used to form the path to save preferences. Defaults to GarageGames
// if not specified.
// The name of the game. Used to form the path to save preferences. Defaults to C++ engine define TORQUE_GAME_NAME
// if not specified.
// Appending version string to avoid conflicts with existing versions and other versions.
Version.SetCompanyAndProduct("GarageGames", "Torque6");

ModuleDatabase = new ModuleManager("ModuleDatabase");
AssetDatabase = new AssetManager("AssetDatabase");

// Make sure they have been created
if (ModuleDatabase.IsDead())
   throw new Exception("ModuleDatabase not found");
if (AssetDatabase.IsDead())
   throw new Exception("AssetDatabase not found");

// Set module database information echo.
ModuleDatabase.EchoInfo = false;

// Set asset database information echo.
AssetDatabase.EchoInfo = false;

// Set the asset manager to ignore any auto-unload assets.
// This cases assets to stay in memory unless assets are purged.
AssetDatabase.IgnoreAutoUnload = true;

// Scan modules.
ModuleDatabase.ScanModules("modules");

// Scan shared modules
ModuleDatabase.ScanModules("../shared-modules");

// Load AppCore module.
ModuleDatabase.LoadExplicit("AppCore");
ModuleDatabase.LoadExplicit("NetworkCore");

// Load the modules needed for this example
ModuleDatabase.LoadExplicit("Console");
ModuleDatabase.LoadExplicit("GUIExample");
ModuleDatabase.LoadExplicit("SysGUIExample");
```

For these:
```C
function onExit()
{
    // Unload the AppCore module.
    ModuleDatabase.unloadExplicit( "AppCore" );
}

function androidBackButton(%val)
{
	if (%val) {
		//Add code here for other options the back button can do like going back a screen.  the quit should happen at your main menu.

		quit();
	}

}
```

We can simply add new C# methods, and annottate them with the _ConsoleFunction_ attribute like this:

```C#
[ConsoleFunction]
public static void onExit()
{
   // Unload the AppCore module.
   ModuleDatabase.UnloadExplicit("AppCore");
}

[ConsoleFunction]
public static void androidBackButton(string val)
{
   // Quit on button down
   if (val == "1")
      Engine.Quit();
}
```

Then for the _00-Console/modules/GUIExample/main.tcs_ we have TorqueScript like this:
```C
function GUIExample::create(%this)
{   
    Console.add( TamlRead("./gui/ExampleDialog.gui.taml") );
    Canvas.pushDialog(ExampleDialog);
}

function GUIExample::destroy( %this )
{

}
```

For this, we need a ConsoleClass:
```C#
[ConsoleClass]
class GUIExample : SimSet
{
   public void create()
   {
      ModuleDefinition ConsoleModule = new ModuleDefinition("Console");
      ConsoleModule.Add(Engine.TamlRead("modules/GUIExample/1/gui/ExampleDialog.gui.taml", "xml"));
      GuiCanvas Canvas = new GuiCanvas("Canvas");
      Canvas.PushDialog(new GuiControl("ExampleDialog"), 0);
   }

   public void destroy()
   {
      //
   }
}
```

Finally, the _SysGUIExample/main.tcs_ file can be replaced with:
```C#
[ConsoleClass]
class SysGUIExample : SimSet
{
   public void create()
   {
      SysGUI.BeginScrollArea("My first SysGUI Dialog!", 5, 5, 200, 200);
      SysGUI.Separator();
      SysGUI.Label("Hello World!");
      SysGUI.CheckBox("Checked!", true);
      SysGUI.CheckBox("Unchecked!", false);
      SysGUI.Button("Click Me.", "");
      SysGUI.TextInput("Put Text: ", "In Here!");
      SysGUI.Separator();
      SysGUI.EndScrollArea();
      SysGUI.SetEnabled(true);
   }

   public void destroy()
   {
      //
   }
}
```

And that's it!

Oh no, just one final thing! Remember to replace the `ScriptFile="main.tsc"` from all the _module.taml_