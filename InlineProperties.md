### Usage example
```cs
using WeaverAnnotations.Attributes;
[assembly: InlineProperties]
```
### Effect
- Adds `[MethodImpl(MethodImplOptions.AggressiveInlining)]` to all property accessors