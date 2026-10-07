# What are modules?
Modules are scope seperators for classes, field & properties.

# Defining module
Firstly use the keyword module then name and double dot defining scope, lastly don't forget about end keyword to close the scope.
```lua
module Lorem:
end
```

# Communication between modules
Define module `Lorem` class `Ipsum` method `Dolor`. Then let module `Sit` class `Amet` method **`Consectetur`** call defined method in class `Ipsum`.
```lua
module Lorem:
	public class Ipsum:
		public static method Dolor()
		end
	end
end

module Sit:
    public class Amet:
		public static method Consectetur()
			Lorem.Ipsum.Dolor();
		end
    end
end
```

# File based modules
File based module is defined once on top of the file and everything under is included in the module.
* This type of definition doesn't require end keyword to close the scope.
```lua
module Lorem;
public class Ipsum:
	public static method Dolor()
	end
end
```
### Invalid case
Only one file based module can be defined for this entire file.
* When defining another one under it will not compile with exception %exceptionHere%
```lua
module Lorem;
public class Ipsum:
	public static method Dolor()
	end
end

module Sit;
public class Amet:
	public static method Consectetur()
		Lorem.Ipsum.Dolor();
	end
end
```

