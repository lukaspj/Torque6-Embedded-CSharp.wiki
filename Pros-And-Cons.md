# C-Sharp

## Pros

+ Use any existing .net framework 
+ Modern syntax
+ Support for script-side threads
+ Statically typed
+ Modern state-of-the-art IDE's available
+ Familiarity for new developers
+ Can operate outside the bounds of the engine (liberty for scripters)
+ Less overhead, 30-70 instructions per engine-call (excluding marshalling)
+ Fast

## Cons

- Can operate outside the bounds of the engine (liberty for hackers)
- Relies on a CLR-runtime
- Does not simply run wherever the engine runs, you now have two codebases that has to be platform-independent
- Hot-reload is dangerous

# TorqueScript

## Pros

+ Stringly-typed (easy and fast prototyping)
+ Native to the engine
+ Safe hot-reload
+ Interpreted, no compilation
+ Is designed to work well with how the engine is designed
+ Easy sandboxing

## Cons

- Interpreted, slow
- Unfamiliar syntax for new developers