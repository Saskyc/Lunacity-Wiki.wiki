## What is method?


## Definition

```lua
accessor method Name():
end
```

## Returning value
Definition:

* This although throws exception as no value is thrown.
```lua
accessor method returns Type Name():
end
```

Example:
```lua
public method returns Int GetOne():
    return 1
end
```

## Arguments
Definition:

```lua
accessor method Name(type name, type anotherName, type thirdName):
end
```

Example:

```lua
public method returns Int PowerTwo(Int n):
    return n * n;
end
```

## Creates
Creates is special method that allocates targeted class into new object.

* Usually defined inside object that is allocated by calling this method.
* [Constructor] is used for runtime, so it map `new` keyword to `Ipsum` class resulting in `new Ipsum(int)`

Definition
```lua
public static method creates TargetedClass Name(args):
end
```

Example
```lua
module Lorem:
    public class Ipsum:
        public int Dolor
        [Constructor]
        public static method creates Ipsum Ctor(int dolor):
            self.Dolor = dolor
            return self
        end
    end
end
```
