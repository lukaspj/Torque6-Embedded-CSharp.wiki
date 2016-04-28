# The attributes
`[ScriptEntryMethod]` - Attach this to the method you want the engine to call as the entry point, similar to the old "top-level main.cs file".
Example:
```C#
[ScriptEntryPoint]
public static void EntryPoint()
{
   Console.Print("Torque6!");
}
```

`[ConsoleFunction]` - Attach this to static methods, that has a name that matches the TorqueScript name for the corresponding function.
Example:
```C#
[ConsoleFunction]
public static void onExit()
{
   // Clean up
}
```

`[ConsoleClass]` - Attach this to either a class that represents a script-defined console class.
Example:
```C#
[ConsoleClass]
class GUIExample : SimSet
{
   // Called with "GUIExample.create();"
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

# Working with console objects
You can get a SimObject by either name or id:
```C#
SimObject object1 = new SimObject("SomeExistingObject");
SimObject object2 = new SimObject(42);
```

You can easily cast up and down the inheritance tree with the `As` method, but beware that this can cast something to a type it isn't, so it isn't safe you have to know what you are doing.
Example:
```C#
ModuleDefinition ConsoleModule = new ModuleDefinition("Console");
SimObject obj = ConsoleModule.As<SimObject>();
ModuleDefinition def2 = obj.As<ModuleDefinition>();
```
It is mostly useful for cases like this:
```C#
MeshComponent mesh = spheres.FindComponent("TestSphere2").As<MeshComponent>();
```

# Creating new objects
Creating new instances of objects works very similarly to how it is in C++, you create the object, then you register it:
```C#
// Create some dwarfs!
SceneEntity spheres = new SceneEntity
{
   Template = "MaterialExample:TestSpheres",
   Position = Point3F.Zero(),
   Rotation = Point3F.Zero()
};

// Register the object! (Similar to how you do it in C++)
spheres.RegisterObject();
```

# Accessing globals
Setting and getting globals are done as so (notice that it is **without** the dollar-sign):
```C#
bool b = Globals.GetBool("SomeGlobal");
Globals.SetBool("SomeGlobal", true);
string s = Globals.GetString("SomeGlobal2");
Globals.SetString("SomeGlobal2", "asd");
int i = Globals.GetInt("SomeGlobal3");
Globals.SetInt("SomeGlobal3", 42);
float f = Globals.GetFloat("SomeGlobal4");
Globals.SetFloat("SomeGlobal4", 42.0);
```
