### Testing Scenario

For integration tests, after some analises we've decided whether using BDD or not, and our decision was not using it for Integrated tests because the test's scenarios are plenty similar and it was difficulting to mantain the scenarios updated, impacting on effort and time of the project. So, the best and enough approach was adopt as used in unit testing phase.

The test context code will be as bellow;

**First**, we need to declare some global objects into your test class, then bellow we suggested such objects declarings:

```csharp
 private static UriBuilder uriBuilder; // This object will be used to stow the URI of wich test.
 private static IHttpGetRequest _httpGetRequest = new HttpGetRequest(); //Global object declaration to implement GET request in your test class.
 private static IHttpPostRequest _httpPostRequest = new HttpPostRequest();//Global object declaration to implement POST request in your test class.
 private static IHttpPutRequest _httpPutRequest = new HttpPutRequest();//Global object declaration to implement PUT request in your test class.
 private static IHttpDelRequest _httpDelRequest = new HttpDelRequest();//Global object declaration to implement DEL request in your test class.
 private static IOAuthentication _oauthAuthentication = new OAuthentication();//Global object declaration to implement OAuth request in your test class.
```

**Second**, it's recomended to initialize the URIBuilder in the class's constructor, as below:
<br/> Obs.: As the example below, we are initializing the object with the service url that is stowed within the file BaseEnvironment.json.
```csharp

 public ClassNameContructor(ScenarioContext scenarioContext)
 {
     this.scenarioContext = scenarioContext;
     uriBuilder = new UriBuilder(this.scenarioContext.BaseEnvironmentObj["endpoints"]["service_1"].ToString());
 }

```
**Third**, follow below the suggested testing writen to standardize your tests cases.

```csharp
[Theory]
[InlineData(<your input pre-condition 1>, <pre-condition 2>, <expected result>)]
public void TC_03_AssertActionPUTApiValuesByID_OK(string tesCaseName, string resourcePath, HttpStatusCode expectedResult)
{
    //Arrange
    `Your pre-conditions development.......`

    //Act
    `Your processing development.......`

    //Assert
    `your Asserting responses.......`
}

```

Let's go through out these scenario's parts:

- **Arrange**

In the arrange we need first to have our URIBuilder object. For this, it needed to declare the object as a global variable and initialize it in the test class constructor.

```csharp
public class ValuesControllerIntegratedTest : IClassFixture<ScenarioContext>
{
    readonly ScenarioContext scenerioContext;
    private static UriBuilder uriBuilder;

    public ValuesControllerIntegratedTest(ScenarioContext scenearioContext)
    {
        this.scenerioContext = scenearioContext;
        uriBuilder = new UriBuilder(scenerioContext.BaseEnvironmentObj["endpoints"]["service_1"].ToString());
    }
}
```

And coming back to your test case, you will need to set the resource path into your URIBuilder object and in case of your request be POST, PUT, you need to setup the paramsBody object using method from the QAtestingCore Utils, as bellow:

```csharp
[Theory]
[InlineData("TESTE03", "/userinformation/101", HttpStatusCode.OK)]
public void TC_03_AssertActionPUTApiValuesByID_OK(string tesCaseName, string resourcePath, HttpStatusCode expectedResult)
{
    //Arrange

    uriBuilder.Path = resourcePath;

    var paramsBody = RetrieveTestData.GetRequestParameters(scenerioContext.BaseEnvironmentObj["testDataPath"]["filePath"].ToString(), tesCaseName);

    //Act


    //Assert
    
}

```
- **Act Context**

We must have an variable to get the response and use the instance of the object that allow you to use the method MakePutRequest (Please consider the same aproach to perform the same usage of the others actions verb like POST,DEL,GET etc...).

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

}
```
- **Assert Context**

Asserting the responses depends on your tests expected results, there are methods that cover the most common validations, but it´s possible to develop your personal asserting method.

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
`Observation: 
During hands-on code, there will be documentation that helps to understand the methods and it´s arguments.`