# Common Moq Patterns for PnP Testing

This document provides additional Moq patterns specifically useful for PnP Core SDK testing.

## Setup Patterns

### It.IsAny<T> vs Specific Values

```csharp
// Use It.IsAny<T> when you don't care about the specific value
mockList.Setup(l => l.GetItemByIdAsync(It.IsAny<int>()))
    .ReturnsAsync(mockItem.Object);

// Use specific values when testing with particular inputs
mockList.Setup(l => l.GetItemByIdAsync(123))
    .ReturnsAsync(specificItem.Object);

// Use It.Is<T> for conditional matching
mockList.Setup(l => l.GetItemByIdAsync(It.Is<int>(id => id > 0)))
    .ReturnsAsync(mockItem.Object);
```

### Callback for Side Effects

```csharp
// Capture arguments passed to a method
Dictionary<string, object> capturedValues = null;

mockItems.Setup(i => i.AddAsync(It.IsAny<Dictionary<string, object>>()))
    .Callback<Dictionary<string, object>>(values => capturedValues = values)
    .ReturnsAsync(mockItem.Object);

// Later in test
await service.CreateItem("Test");
Assert.IsNotNull(capturedValues);
Assert.AreEqual("Test", capturedValues["Title"]);
```

### Sequential Returns

```csharp
// Return different values on successive calls
mockList.SetupSequence(l => l.GetItemByIdAsync(1))
    .ReturnsAsync(mockItem1.Object)
    .ReturnsAsync(mockItem2.Object)
    .ReturnsAsync(mockItem3.Object);

// First call returns mockItem1, second returns mockItem2, etc.
```

### Throwing Exceptions

```csharp
// Simulate error conditions
mockList.Setup(l => l.GetByTitleAsync("NonExistent", It.IsAny<Expression<Func<IList, object>>[]>()))
    .ThrowsAsync(new ArgumentException("List not found"));

// Test that your code handles the exception
await Assert.ThrowsExceptionAsync<ArgumentException>(
    async () => await service.GetList("NonExistent"));
```

### Property Setters

```csharp
// Mock property get and set
var titleValue = "";
mockItem.SetupGet(i => i["Title"]).Returns(() => titleValue);
mockItem.SetupSet(i => i["Title"] = It.IsAny<object>())
    .Callback<string, object>((key, value) => titleValue = value?.ToString());

// Or use SetupProperty for automatic backing
mockItem.SetupProperty(i => i.Title);
```

## Verification Patterns

### Verify Specific Arguments

```csharp
// Verify exact arguments
mockItems.Verify(i => i.AddAsync(It.Is<Dictionary<string, object>>(d =>
    d["Title"].ToString() == "Expected Title" &&
    d["Status"].ToString() == "Active")),
    Times.Once);
```

### Verify Order of Calls

```csharp
var sequence = new MockSequence();

mockList.InSequence(sequence)
    .Setup(l => l.LoadAsync(It.IsAny<Expression<Func<IList, object>>[]>()))
    .Returns(Task.CompletedTask);

mockItems.InSequence(sequence)
    .Setup(i => i.AddAsync(It.IsAny<Dictionary<string, object>>()))
    .ReturnsAsync(mockItem.Object);

// Calls must happen in this order
```

### Verify No Other Calls

```csharp
mockItems.VerifyNoOtherCalls();

// Useful to ensure methods aren't called unexpectedly
```

### Custom Verification Messages

```csharp
mockList.Verify(
    l => l.GetByTitleAsync("MyList", It.IsAny<Expression<Func<IList, object>>[]>()),
    Times.Once,
    "Expected GetByTitleAsync to be called exactly once with 'MyList'");
```

## Complex Object Setup

### Nested Object Graphs

```csharp
// Setup deeply nested hierarchy
var mockContext = new Mock<IPnPContext>();
var mockWeb = new Mock<IWeb>();
var mockSite = new Mock<ISite>();
var mockRootWeb = new Mock<IWeb>();

mockContext.Setup(c => c.Web).Returns(mockWeb.Object);
mockContext.Setup(c => c.Site).Returns(mockSite.Object);
mockSite.Setup(s => s.RootWeb).Returns(mockRootWeb.Object);
mockRootWeb.Setup(w => w.Title).Returns("Root Site");

// Now you can access: context.Site.RootWeb.Title
```

### Setup Multiple Interfaces

```csharp
// When object implements multiple interfaces
var mockListItem = new Mock<IListItem>();
mockListItem.As<IDataModel>().Setup(d => d.HasChanges).Returns(true);
mockListItem.As<IQueryableDataModel>().Setup(q => q.IsPropertyAvailable("Title")).Returns(true);
```

## Collection Mocking Patterns

### Mocking LINQ Operations on Collections

```csharp
var mockItems = new Mock<IListItemCollection>();
var itemsList = new List<IListItem> { mockItem1.Object, mockItem2.Object, mockItem3.Object };

// Setup for LINQ queries
mockItems.As<IQueryable<IListItem>>()
    .Setup(m => m.Provider)
    .Returns(itemsList.AsQueryable().Provider);
mockItems.As<IQueryable<IListItem>>()
    .Setup(m => m.Expression)
    .Returns(itemsList.AsQueryable().Expression);
mockItems.As<IQueryable<IListItem>>()
    .Setup(m => m.ElementType)
    .Returns(itemsList.AsQueryable().ElementType);
mockItems.As<IQueryable<IListItem>>()
    .Setup(m => m.GetEnumerator())
    .Returns(itemsList.GetEnumerator());

// Now LINQ queries like .Where(), .FirstOrDefault() work
```

### Mocking Indexer Access

```csharp
// For collections with indexer access
var dictionary = new Dictionary<string, object>
{
    ["Title"] = "Test",
    ["Status"] = "Active"
};

mockItem.Setup(i => i[It.IsAny<string>()])
    .Returns<string>(key => dictionary.ContainsKey(key) ? dictionary[key] : null);

// Or for type-safe indexers
mockCollection.Setup(c => c[It.IsAny<int>()])
    .Returns<int>(index => itemsList[index]);
```

## Advanced Async Patterns

### CancellationToken Support

```csharp
mockList.Setup(l => l.LoadAsync(
    It.IsAny<Expression<Func<IList, object>>[]>(),
    It.IsAny<CancellationToken>()))
    .Returns(Task.CompletedTask);

// Test cancellation
var cts = new CancellationTokenSource();
cts.Cancel();

mockList.Setup(l => l.LoadAsync(
    It.IsAny<Expression<Func<IList, object>>[]>(),
    It.IsAny<CancellationToken>()))
    .Returns<Expression<Func<IList, object>>[], CancellationToken>(
        (props, ct) => ct.IsCancellationRequested
            ? Task.FromCanceled(ct)
            : Task.CompletedTask);
```

### Progress Reporting

```csharp
mockContext.Setup(c => c.ExecuteAsync(
    It.IsAny<BatchRequest>(),
    It.IsAny<IProgress<BatchProgress>>()))
    .Callback<BatchRequest, IProgress<BatchProgress>>((req, progress) =>
    {
        progress?.Report(new BatchProgress { PercentComplete = 50 });
        progress?.Report(new BatchProgress { PercentComplete = 100 });
    })
    .Returns(Task.CompletedTask);
```

## Reusable Mock Builders

Create helper methods for common setups:

```csharp
public static class MockPnPHelpers
{
    public static Mock<IPnPContext> CreateMockContext(string siteUrl = "https://contoso.sharepoint.com")
    {
        var mockContext = new Mock<IPnPContext>();
        var mockWeb = new Mock<IWeb>();

        mockContext.Setup(c => c.Web).Returns(mockWeb.Object);
        mockContext.Setup(c => c.Uri).Returns(new Uri(siteUrl));

        return mockContext;
    }

    public static Mock<IList> CreateMockList(string title, Guid? id = null)
    {
        var mockList = new Mock<IList>();
        var mockItems = new Mock<IListItemCollection>();

        mockList.Setup(l => l.Id).Returns(id ?? Guid.NewGuid());
        mockList.Setup(l => l.Title).Returns(title);
        mockList.Setup(l => l.Items).Returns(mockItems.Object);

        return mockList;
    }

    public static Mock<IListItem> CreateMockListItem(int id, Dictionary<string, object> fields)
    {
        var mockItem = new Mock<IListItem>();

        mockItem.Setup(i => i.Id).Returns(id);
        mockItem.Setup(i => i["ID"]).Returns(id);

        foreach (var field in fields)
        {
            var value = field.Value;
            mockItem.Setup(i => i[field.Key]).Returns(value);
        }

        return mockItem;
    }
}

// Usage:
var mockContext = MockPnPHelpers.CreateMockContext();
var mockList = MockPnPHelpers.CreateMockList("TestList");
var mockItem = MockPnPHelpers.CreateMockListItem(1, new Dictionary<string, object>
{
    ["Title"] = "Test Item",
    ["Status"] = "Active"
});
```

## Performance Considerations

### Lazy Setup

```csharp
// Don't setup everything upfront if not needed
// Setup only when accessed
Mock<IList> mockList = null;

mockLists.Setup(l => l.GetByTitleAsync("TestList", It.IsAny<Expression<Func<IList, object>>[]>()))
    .ReturnsAsync(() =>
    {
        if (mockList == null)
        {
            mockList = new Mock<IList>();
            // Setup mockList here
        }
        return mockList.Object;
    });
```

### Reuse Mocks Across Tests

```csharp
[TestClass]
public class SharePointServiceTests
{
    private Mock<IPnPContext> _mockContext;
    private Mock<IWeb> _mockWeb;

    [TestInitialize]
    public void Setup()
    {
        _mockContext = new Mock<IPnPContext>();
        _mockWeb = new Mock<IWeb>();
        _mockContext.Setup(c => c.Web).Returns(_mockWeb.Object);
    }

    [TestCleanup]
    public void Cleanup()
    {
        // Reset mocks between tests if needed
        _mockContext.Reset();
        _mockWeb.Reset();
    }
}
```

## Debugging Tips

### Enable Mock Behavior Tracing

```csharp
// Set MockBehavior to Strict to catch unexpected calls
var mockList = new Mock<IList>(MockBehavior.Strict);

// This will throw if any method is called that wasn't explicitly setup
```

### Inspect Invocations

```csharp
// See all invocations on a mock
var invocations = mockList.Invocations;
foreach (var invocation in invocations)
{
    Debug.WriteLine($"Method: {invocation.Method.Name}");
    Debug.WriteLine($"Arguments: {string.Join(", ", invocation.Arguments)}");
}
```

### Setup with Logging

```csharp
mockItems.Setup(i => i.AddAsync(It.IsAny<Dictionary<string, object>>()))
    .Callback<Dictionary<string, object>>(values =>
    {
        Console.WriteLine("AddAsync called with:");
        foreach (var kvp in values)
        {
            Console.WriteLine($"  {kvp.Key}: {kvp.Value}");
        }
    })
    .ReturnsAsync(mockItem.Object);
```
