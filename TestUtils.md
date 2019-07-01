### Getting Inside

TestUtils provides the static methods that allows to perfom different actions along the testautomation, like read and retrieve data from jsonfiles. Transform the readen data to different types like String, Object<Generics>, JsonObject etc...
On this namespace is expected to record all functions that transform data in runtime.

```csharp
using QATestingCore.IntegratedTests.TestUtils;
```

Please, below you have how to implement it on test context:

### GetResourceAsString

![retrivedataasstring](https://user-images.githubusercontent.com/39283957/60437578-0aa65600-9be5-11e9-9aaa-dea9dc23cab4.png)

### GetResourceAsJObject

![retrivedataasobject](https://user-images.githubusercontent.com/39283957/60437872-a8018a00-9be5-11e9-8f8b-70efd843ee94.png)

### GetRequestParameters<T> - Returning as Generics

![retrivedatagenerics2arg](https://user-images.githubusercontent.com/39283957/60439191-c026d880-9be8-11e9-927e-9368508336c4.png)

### GetRequestParameters - Returning as Object

![retrivetestparams](https://user-images.githubusercontent.com/39283957/60439445-46dbb580-9be9-11e9-944f-cb61bce4acab.png)