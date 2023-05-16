
Below is a list of all the things that people need to be able to do with the C API.


1. Create instances of builtin types and perform operations on them
2. Define function and call them
3. Create classes and instantiate them
4. Raise and handle exceptions
5. Import modules
6. Manage threads
7. Manage sub-interpreters
8. Handle and send signals

## (debuggers, profiler, hits, accelerators)

9. Hook into a running interpreter, observe and manipulate internals with low overhead 

## Embedders

10. Interact with the execution model and program lifetime 
11. represent complex data models in a way Python can use without having to make deep copies 

## language bindings

12. create custom objects (e.g. function/module objects, traceback entries) that match the behavior of some equivalent Python code as closely as possible 

13. dynamically create objects that are static in traditional C extensions (e.g. classes/modules), and need CPython to manage their state and lifetime. 

14. adapt foreign objects (strings, GC'd containers) well as possible, and with low overhead 

15. adapt exotic mechanisms, execution models and guarantees to the Python way (green threads/continuations, one-writer-or-multiple-readers semantics, virtual multiple inheritance, 1-based indexing, super-long inheritance chains, ...)