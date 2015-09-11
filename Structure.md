Library provides following classes:

1. Application;
1. Set of classes inherited from Definition: Flag (definitions).

## Application
Application class defines global script behavior. User can define own class inherited form Application to customize the behavior and/or define script options.

## Definitions
Definitions provide a way to create script options.
* Definition is abstract base class for any definition;
* Flag is a definition which makes boolean option.

## Main function
In order to start script user need to call main function from the library:
```python
from actuator.application import main

if __name__ == '__main__':
    exit(main())
```