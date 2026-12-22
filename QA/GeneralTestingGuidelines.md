# General Testing Guidelines

* All automated tests should be named with the Should syntax.
* All automated tests should use the Arrange, Act, Assert pattern. 
* If a JIRA, Azure DevOps User Story, or Trello is given as a reference then include the link in a comment.

```csharp
    /// <summary>
    /// User Story: https://trello.com/c/U8c2Lgco/826-add-two-numbers
    /// </summary>
    [Fact]
    public void Should_Return_Sum_For_Two_Numbers()
    {
        // Arrange
        var calculator = new Calculator();
        int expected = 5;

        // Act
        int actual = calculator.Add(2, 3);

        // Assert
        Assert.Equal(expected, actual);
    }
```

## Automated Unit Tests
* Each unit test verifies business logic in a class/module or function.  This is especially important for complex logic with specific requirements.
* Create tests for all validations
* Do not call databases or services. Use a mocking framework to mock out any services.
* Unit Test cases should be independent
* Unit Test cases should be able to be run in any order
* Unit Tests should be run in parallel

## Automated Integration Tests
* Perform testing of REST endpoints
* Use an in memory Sqlite database for execution in GitHub actions.
* If needed for testing, seed data in the in memory Sqlite database.
* Try to run Integration Tests in parallel.

## Performance Testing
* The application or initial web page should load in less than a second.  Create a performance test.
* Web Pages and Dialogs should load in less than a second. Create a performance test. Create a performance test file with the name of the Page followed by PerformanceTests example:  
    ```csharp
    LoginPagePerformanceTests.cs
    ```
* Any operation initiated by a user should finish in less than a second.  Create a performance test.

## Automated User Interface Testing
* Create a smoke test that the only thing it does is ensure that the application loads with no JavaScript errors.  
* Test each web page or dialog according to the specifications.
* Use a Page Object Model where each web page has a corresponding model.
* Implement workflows where activities like creating a user and logging in can be consumed easily by automated tests.
* Run in headless mode for speed and in the pipelines.
* Run UI Tests in parallel with two threads
