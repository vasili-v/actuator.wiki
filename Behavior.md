When user defines its own application class following happens:

1. Before class has been defined: all definitions which belong to the class are wrapped to _UnboundDefinition;
2. After class has been defined: class is registered as application class (instead base class).

On main call:

1. Instance of registered application class is created (call to class method `__new__` happens)
2. Before it has been initialized (before call to `__init__`) whole set of instances for definitions are created and bound to the application instance

# Binding of definitions to parent
Right after application class has been defined for each its definition _UnboundDefinition captures class of definition itself and all its initialization arguments. It tries to extract value of "name" argument by position or keyword. If argument does not have value (but `__init__` method have the argument) or its value is `auto` library marks the definition as requires automatic name.