### Testing Scenario

For integration tests, after some analises we've decided whether using BDD or not, and our decision was not using it for Integrated tests because the test's scenarios are plenty similar and it was difficulting to mantain the scenarios updated, impacting in effort and time of the project. So, the best and enough approch was adopt as used in unit testing phase.

The test context code will be as bellow;

```csharp
        [Theory]
        [InlineData(<your input pre-condition 1>, <pre-condition 2>, <pre-condition 3>)]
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

In the arrange we need first to have our URIBuilder object. For this it needed to declare the object as a global variable and initialize it in the test class constructor.

