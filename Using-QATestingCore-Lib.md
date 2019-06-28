## Understanding The Interfaces

### ActionsHandler NameSpace

In this namespace there are all classes that contains methods to make all services call, using the http actions GET, POST, PUT, DEL. It`s extensible for others http actions, in case of needed.

```csharp
using QATestingCore.IntegratedTests.ActionsHandler;
```

### Making GET Requests

```csharp
[Theory]
[InlineData("/userinformation/101", HttpStatusCode.OK)] 
public void TC_04_AssertActionDELApiValuesByID_OK(string resourcePath, HttpStatusCode expectedResult)
{
    //Arrange
    uriBuilder.Path = resourcePath;

    //Act   
    var response = _httpDelRequest.MakeDeleteRequest(uriBuilder);

    //Assert
    var result = StatusCodeAssertions.AssertStatusCode(response.StatusCode, expectedResult);
    Assert.True(result);
}
```
### Making POST Requests

```csharp
[Theory]
[InlineData("TESTE02", "/Api/Value", HttpStatusCode.Created)]
public void TC_02_AssertActionPOSTApiValuesByID_OK(string tesCaseName, string resourcePath, HttpStatusCode expectedResult)
{
    //Arrange
    uriBuilder.Path = resourcePath;

    var paramsBody = RetrieveTestData.GetRequestParameters(scenerioContext.BaseEnvironmentObj["testDataPath"]["filePath"].ToString(), tesCaseName);

    //Act
    var response = _httpPostRequest.MakePostRequet(uriBuilder, paramsBody);

    //Assert
    Assert.Equal(expectedResult, response.StatusCode);
}
```
### Making PUT Requests

```csharp
[Theory]
[InlineData("TESTE03", "/userinformation/101", HttpStatusCode.OK)]
public void TC_03_AssertActionPUTApiValuesByID_OK(string tesCaseName, string resourcePath, HttpStatusCode expectedResult)
{
    //Arrange
    uriBuilder.Path = resourcePath;

    var paramsBody = RetrieveTestData.GetRequestParameters(scenerioContext.BaseEnvironmentObj["testDataPath"]["filePath"].ToString(), tesCaseName);

    //Act
    var response = _httpPutRequest.MakePutRequest(uriBuilder, paramsBody);

    //Assert
    var result = StatusCodeAssertions.AssertStatusCode(response.StatusCode, expectedResult);
    Assert.True(result);
}
```
### Making DEL Requests

```csharp
[Theory]
[InlineData("/userinformation/101", HttpStatusCode.OK)]
public void TC_04_AssertActionDELApiValuesByID_OK(string resourcePath, HttpStatusCode expectedResult)
{
    //Arrange
    uriBuilder.Path = resourcePath;

    //Act   
    var response = _httpDelRequest.MakeDeleteRequest(uriBuilder);

    //Assert
    var result = StatusCodeAssertions.AssertStatusCode(response.StatusCode, expectedResult);
    Assert.True(result);
}
```