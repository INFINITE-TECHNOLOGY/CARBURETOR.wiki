# Infinite Technology ∞ Carburetor 🌀

## Purpose

Carburetor provides a foundation for other libraries (such as [Blackbox](https://github.com/INFINITE-TECHNOLOGY/BLACKBOX)) to automatically generate Groovy Semantic code based on Carburetor configuration and inject it into User code during the Compilation stage resulting in a possibility to intercept and interact with application run-time events:

- Method/constructor Start
- Method Result return
- Method/constructor End
- Method/constructor Exception
- Statement Start
- Statement Start
- Statement End
- Control Statements (return, break, continue, throw)
- Expression evaluation Start
- Expression evaluation Result
- Expression evaluation Exception
- Expression evaluation End

## In short

Carburetor-based annotations inject a lot of implementation-specific infrastructure code (such as logging, profiling, security, etc) without affecting the user program logic.

Granularity of injected code can be defined by the user (programmer) up to:
- Method Exceptions logging (exception and causing method arguments are logged)
- Method invocation logging (method arguments and result are logged)
- Statement-level logging
- Expression-level logging

## Features

### Code writing stage

#### Carburetor-based annotations

Carburetor-based annotations are applicable to:
- Methods
- Constructors
- Classes (has same effect as to mark all methods and constructors in the class with same annotation)

#### 