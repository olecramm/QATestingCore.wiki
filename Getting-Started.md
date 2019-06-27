# Getting Started with the QATestingCore

## Basic Usage
Once you have already loaded QAtestingCore from Nuget into your testing project dependencies, we will have some steps to setup your testing project properly.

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
```
- Now, create into you testing project the a jsonfile as `BaseEnvironment.json` (As Image bellow):


