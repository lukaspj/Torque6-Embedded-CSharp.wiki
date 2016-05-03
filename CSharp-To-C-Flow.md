# Functions
Namespace functions, are static functions on classes in _Torque6.Engine.Namespaces_. The static function wraps around a call to an unsafe delegate which will call directly into the C-Interface which will execute the query.
This makes it a very direct path, the function pointers are loaded when you call the function, and cached for later calls to the same function.

Example, `Console.Print("foo");` calls:

```cpp
      public static void Print(string text)
      {
         InternalUnsafeMethods.Console_Print(text);
      }
```

Which then calls the unmanaged function like this:

```cpp
         [UnmanagedFunctionPointer(CallingConvention.Cdecl)]
         private delegate void _Console_Print(string text);
         private static _Console_Print _Console_PrintFunc;
         internal static void Console_Print(string text)
         {
            if (_Console_PrintFunc == null)
            {
               _Console_PrintFunc =
                  (_Console_Print)Marshal.GetDelegateForFunctionPointer(Interop.Torque6.DllLoadUtils.GetProcAddress(Interop.Torque6.Torque6LibHandle,
                     "Console_Print"), typeof(_Console_Print));
            }

            _Console_PrintFunc(text);
         }
```


# Methods
Methods on objects works in very much the same way, except you call it on an instance of a class, and that class holds a pointer to the object which it sends to the C-Interface. It uses SimObjectPtr's, so it checks if the object has been removed in the meantime, and will cast an `SimObjectPointerInvalidException` if the object has died.