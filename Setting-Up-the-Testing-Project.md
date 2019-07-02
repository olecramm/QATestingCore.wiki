### First

Let´s setup your project dependencies using `Nuget Package Solution Center`.

We will consider the following libraries:
- Xunit
- QATestingCore

Or setup directly in the file `XUnitTestProject.csproj ` adding as following

```csharp
  <ItemGroup>
    <PackageReference Include="Microsoft.NET.Test.Sdk" Version="15.9.0" />
    <PackageReference Include="QATestingCore.IntegratedTests" Version="1.0.0" />
    <PackageReference Include="xunit" Version="2.4.0" />
    <PackageReference Include="xunit.runner.visualstudio" Version="2.4.0" />
  </ItemGroup>
```
Once you have already setup your testing project dependencies, we will have some steps to setup in your testing project properly.

### Second

We suggest to create the following folder structure to organize better your testing project in a standardized manner.

![foldersstructcolpased](https://user-images.githubusercontent.com/39283957/60276554-3ae2b180-98d2-11e9-8488-fde5504445fe.png)


**Folder's Description:**

  Model      - Stows the classes that represent your object's properties.

  ObjectTest - Stows the classes that represent your tests scenarios.

  TestData   - Stows the json file that represent your tests data (Pre-requirements, Expected results, JsonSchema) 

### Third

In the folder "ObjectTest" add a new class that will represents your ObjectTestingClass. Afterward we need to sign our testing class to the xunit Inteface `IClassFixture<ScenarioContext>`, this makes that each time you run your tests, the compiler will execute methods that prapare common pre-conditions to all tests, saving processing and time, for instance, settings data like, endpoints, oauth parameter etc... Do like bellow into your class:

```csharp 
 public class ValuesControllerIntegratedTest : IClassFixture<ScenarioContext>
    {
        readonly ScenarioContext scenerioContext;

        public ValuesControllerIntegratedTest(ScenarioContext scenearioContext)
        {
            this.scenerioContext = scenearioContext;
        }
```
Let´s adding the "using" directives into you testing class as bellow:

```csharp
using System;
using Xunit;
using System.Net;
using XUnitTestProject.Models;
using QATestingCore.IntegratedTests.ActionsHandler;
using QATestingCore.IntegratedTests.TestUtils;
using QATestingCore.IntegratedTests.Assertions;
using QATestingCore.IntegratedTests.Authentications;
```
`We will discuss about each one of those QATestingCore namespaces soon.`

### Fourth

Now, let's create into your testing project root, a jsonfile as `BaseEnvironment.json`. It represents all common datas for your tests scenarios.(As Image bellow):

![base_fileWhite](https://user-images.githubusercontent.com/39283957/60270687-48df0500-98c7-11e9-9b80-31abcc196003.png)

Into this json file we sugest the structure as a sample bellow, but feel free to design by your on:
```xml
{
  "endpoints": {
    "servicename_1": "http://localhost:3000",
    "servicename_2": "http://localhost:3000",
    "servicename_3": "http://localhost:8085"
  },
  "testDataPath": {
    "filePath": "\\TestsData\\ValuesControllerTestsData.json"
  },
  "common-auth": {
    "jwtParams": {
      "key": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ0b3B0YWwuY29tIiwiZXhw",
      "issuer": "theissuer",
      "roleName": "role"
    },
    "RSAParams": {
      "key": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ0b3B0YWwuY29tIiwiZXhw",
      "issuer": "theissuer",
      "roleName": "role"
    }
  }
}
```
### Fifth

Inside the the BaseEnvironment.json file, it´s needed to setup the parameter containing the json file path, in order to the system load it before the first test.
```json
"testDataPath": {
    "filePath": "\\TestsData\\ValuesControllerTestsData.json"
  }

```
Now, build your project and check if all works fine!