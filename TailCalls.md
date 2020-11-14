### Usage
```cs
using WeaverAnnotations.Attributes;
using WeaverAnnotations.Attributes.TailCall;

[assembly: TailCalls(false)]

public static class Example
{
    [ExplicitTailCall(true)]
    public static void ExampleMethod(int i) => i <= 0 ? 1 : i * ExampleMethod(i-1);
}
```
### Effect
Used to add the `tailcall` prefix opcode, which is normally not emitted by the C# compiler.

The bool `TailCalls` defines the default behaviour. True will attempt to insert the tail opcode for all valid calls, false will not.
The `ExplicitTailCall` attribute is used to override the default behaviour for a specific method.

### Notes
A tail call is only valid when the instructions are of this form:
```
call [SomeMethod] //Callvirt and Calli also are valid here.
ret
```
This patch will result in the following form
```
tailcall
call [SomeMethod]
ret
```

A tail opcode preceding a call will discard the current stack frame. This is particularly useful for recursion as it reduces the overall memory costs, but there are also some use cases when you have a non-recursive chain of calls such as the following
```cs
public void Method1()
{
    //Stuff
    this.Method2();
}
public void Method2()
{
    //Stuff
    this.Method3();
}
// So on
```
A tail call used there can help keep the depth of the stack frame under control.