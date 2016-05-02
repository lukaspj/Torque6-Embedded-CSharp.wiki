In the engine, you can call script functions with the `Con::executef` function. For example, this is done in the "shutdownGame" function in the _defaultGame.cc_ file:
```Cpp
   // Perform the exit callback.
   if (Con::isFunction("onExit"))
      Con::executef(1, "onExit");
```

`Con::executef` calls `Con::execute`. In the `execute` function, it will test the CInterface to see if it is able to handle the function, if not it will try and execute it in TorqueScript. This is all handled in the following three lines of code:
```Cpp
const char *execute(S32 argc, const char *argv[])
{
   // ...
      bool result;
      const char* methodRes = CInterface::CallFunction(argv[0], argv + 1, argc - 1, &result);
      if (result)
         return methodRes;
      // Call it in TorqueScript instead ...
   }
}
```

The `CInterface::CallFunction` function calls the `mFunctionCallback` set in the _CInterface_ which the _Torque6_-C#-library binds to the `CallScriptFunction` method in the `EngineCallbacks` class, which uses reflection to find the respective function with the `[ConsoleFunction]` attribute.

For _ConsoleMethods_, the flow is very similar.

The `CInterface::CallFunction` then calls the `mFunctionCallback` set by the `SetCallbacks` function which is invoked by C# with references to the relevant C# functions. 

The Torque6 library sets this function to the `CallFunctionDelegate` in _Interop/Torque6.cs_ which calls the `EngineCallbacks.CallScriptFunction` which will look up in the dictionary of C#-ConsoleFunctions, and invoke the corresponding function. 