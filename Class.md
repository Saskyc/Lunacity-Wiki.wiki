## What is class?
Class is template to later be created as object, can hold fields, properties & methods.

## Accessors
### Public
* Can be called from anywhere, no restrictions.
```lua
public class Name:
end
```
### Private
* Can only be called in the module?
```lua
private class Name:
end
```
### Internal
* Can be accessed inside of module currently defined in and modules in same [family](https://github.com/Saskyc/Lunacity-Wiki/wiki/Modules#family-modules).
* If defined in Sit then Sit.Adipiscing is allowed to use this method.
```lua
internal class Name:
end
```
### Modulewide
* Can **only** be accessed inside of module currently defined in.
* If defined in Sit then Sit.Adipiscing is not allowed to use it, only definitions inside of module sit.
```lua
modulewide class Name:
end
```
### Disallowed
* This class cannot be accessed from anywhere, but the runtime.
```lua
disallowed class Name:
end
```