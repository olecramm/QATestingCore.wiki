### Wrinting Tests

Fistly, setup your project dependencies using `Nuget Package Solution Center` or on the file `XUnitTestProject.csproj ` as:

```csharp
  <ItemGroup>
    <PackageReference Include="Microsoft.NET.Test.Sdk" Version="15.9.0" />
    <PackageReference Include="xunit" Version="2.4.0" />
    <PackageReference Include="xunit.runner.visualstudio" Version="2.4.0" />
  </ItemGroup>
```

Applying good practices for testing software we considered each tests