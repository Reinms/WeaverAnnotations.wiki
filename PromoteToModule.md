### Usage
```cs
using WeaverAnnotations.Attributes;
using WeaverAnnotations.Attributes.PromoteToModule;

[assembly: PromoteToModule]

[Promote]
internal static class Module
{
    static Module() => Console.WriteLine("Module loaded");
}
```
### Effect
The internal static type that has the `Promote` attribute applied will be inserted as the global module type for the assembly. In the above case, this means that the `static Module()` function will be called before anything inside that assembly is accessed.

### Notes
There are some restrictions on exactly what can be promoted. (Somewhat incomplete list)

The type ***must***:
- Be internal
- Be static

The type ***must not***:
- Be public
- Be generic
- Be referenced in another assembly

The type ***may***:
- Contain nested types
- Contain other methods
- Be accessed by types inside the assembly
- Be in a namespace

The type ***should not***:
- Be in a namespace
- Throw any exceptions under any circumstances