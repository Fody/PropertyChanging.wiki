#### Blank VB project on .NET Framework does not compile when PropertyChanging.Fody is added

Using .NET Framework & VB.NET, you will most likely need to insert the following into your .vbproj file:

```xml
<Reference Include="mscorlib" />
<Reference Include="System" />
<Reference Include="Microsoft.VisualBasic" />
```
See [#569](https://github.com/Fody/PropertyChanging/issues/569)