# Getting Started with the QATestingCore

## Basic Usage
Once you have already loaded QAtestingCore lib from Nuget into your testing project dependencies, we will have some steps to setup your testing project properly.

### First
- We neet to add the "using" directives into you testing class as bellow:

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

### Second
- We need to assign our testing class with the xunit Inteface `IClassFixture<ScenarioContext>`, this makes that each time you run your tests, the compiler will execute methods that prapare common pre-consditions to all tests, saving processing and time, for instance, settings data like, endpoints, oauth parameter etc... Do like bellow into your class:

```csharp 
 public class ValuesControllerIntegratedTest : IClassFixture<ScenarioContext>
    {
        readonly ScenarioContext scenerioContext;

        public ValuesControllerIntegratedTest(ScenarioContext scenearioContext)
        {
            this.scenerioContext = scenearioContext;
        }
```
- Now, create into you testing project the a jsonfile as `BaseEnvironment.json` (As Image bellow):

![base_fileWhite](https://user-images.githubusercontent.com/39283957/60270687-48df0500-98c7-11e9-9b80-31abcc196003.png)

- Into this json file we sugest bellow the structure as a sample, but feel free to design by your on:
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