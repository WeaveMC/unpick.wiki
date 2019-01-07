Welcome to the unpick wiki!

Using unpick is pretty simple.  
First, you'll need an `IConstantMapper`. Ithandles mapping inlined values to constant fields. `DataDrivenConstantMapper`, which ships with unpick, should work for most usecases. If it doesn't work for your usecase, simply make and use your own implementation.   

Its constructor takes an `InputStream` of text in [[.unpick format|Unpick-Format]] & an `IConstantResolver`. `IConstantResolver` is used to resolve the type and value of constants when that information is not specified in the .unpick format mappings.  
The only implementation of `IConstantResolver` that ships with unpick is `ClasspathConstantResolver`, which is not suitable for the majority of usecases. As decompilers store the classes being decompiled in a variety of places & ways, it was decided that it was best for users to create their own implementation.

Finally, create an instance of `ConstantUninliner` with the `IConstantMapper` instance you just created, and call either `ConstantUninliner#transform(ClassNode)` or `ConstantUninliner#transformMethod(MethodNode)`. The above methods will modify the passed instance  to uninline all inlined values that [[unpick can unline|Supported-Uninlining]]. 