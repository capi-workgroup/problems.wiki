# Requirements for the C API

Below is a list of all the things that people need to be able to do with the C API.


* Create instances of builtin types and perform operations on them
* Define function and call them
* Create classes and instantiate them
* Raise and handle exceptions
* Import modules
* Manage threads
* Manage sub-interpreters
* Handle and send signals

### Debuggers, profiler, jits, accelerators  (Numba, Austin, Cinder, PyCharm ...)

* Hook into a running interpreter, observe and manipulate internals with low overhead 

### Embedders (e.g. Blender, OBS)

* Interact with the execution model and program lifetime 
* represent complex data models in a way Python can use without having to make deep copies 
* configuring the interpreter (import paths, inittab, sys.argv, ...)
* clean interpreter shutdown and restart
* frozen modules
* running multiple independent interpreters (esp. when embedded in a library that wants to avoid global effects)

### language bindings (pybind11, PyO3, PySide, Cython, ...)

* create custom objects (e.g. function/module objects, traceback entries) that match the behavior of some equivalent Python code as closely as possible 


* dynamically create objects that are static in traditional C extensions (e.g. classes/modules), and need CPython to manage their state and lifetime. 

* adapt foreign objects (strings, GC'd containers) well as possible, and with low overhead 

* adapt exotic mechanisms, execution models and guarantees to the Python way (green threads/continuations, one-writer-or-multiple-readers semantics, virtual multiple inheritance, 1-based indexing, super-long inheritance chains, ...)

### alternative implementations (PyPy, GraalPython, Jython, ...)

* needs the API to be abstract and hide implementation details
* needs specification of the API (in the same sense as in "specification of the Python language"), not only implementation
* very useful: tests of the API to be able to test compatibility (at least with the specification)
* very useful: ABI that can be shared across Python implementations

### alternative APIs (Cython, Argument Clinic, HPy, pythoncapi-compat, ...)

* Minimal and efficient building blocks for accessing CPython.
