When user defines its own application class following happens:

1. Before class has been defined: all definitions which belong to the class are wrapped to _UnboundDefinition;
2. After class has been defined: class is registered as application class (instead base class).

On main call:

1. Instance of registered application class is created (call to class method `__new__` happens)
2. Before it has been initialized (before call to `__init__`) whole set of instances for definitions are created and bound to the application instance