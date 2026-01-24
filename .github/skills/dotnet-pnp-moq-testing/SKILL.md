---
name: .NET PnP SDK Moq Testing
description: Write unit tests for SharePoint PnP Core SDK methods using Moq. Use when creating or modifying .NET unit tests that need to mock PnP SDK interfaces (IPnPContext, IList, IListItem, IWeb, ISite, etc.), set up SharePoint list operations, configure async method returns, or test code that depends on PnP Core SDK components.
---

# .NET PnP SDK Moq Testing

This skill provides comprehensive guidance for writing unit tests for code that uses the SharePoint PnP Core SDK (.NET). The PnP SDK uses interfaces throughout, making it well-suited for mocking with Moq.

## Key Principles

### 1. Always Mock Interfaces, Not Concrete Classes

The PnP Core SDK exposes interfaces like `IPnPContext`, `IList`, `IListItem`, `IWeb`, `ISite`. **Always mock these interfaces**, never attempt to instantiate concrete classes like `PnPContext` directly (they lack public constructors).

```csharp
// CORRECT
var mockContext = new Mock<IPnPContext>();

// INCORRECT - PnPContext has no public constructor
var context = new PnPContext(...); // Won't work
```

### 2. Understand the PnP Object Hierarchy

Common PnP SDK hierarchy:
- `IPnPContext` → Root context object
  - `.Web` → `IWeb` → Current web/site
    - `.Lists` → `IListCollection` → Collection of lists
      - Individual `IList` items
        - `.Items` → `IListItemCollection` → Collection of list items
          - Individual `IListItem` items

### 3. Setup Method Chaining

PnP SDK commonly uses method chaining (fluent API). Set up each level of the chain:

```csharp
var mockContext = new Mock<IPnPContext>();
var mockWeb = new Mock<IWeb>();
var mockLists = new Mock<IListCollection>();
var mockList = new Mock<IList>();

mockContext.Setup(c => c.Web).Returns(mockWeb.Object);
mockWeb.Setup(w => w.Lists).Returns(mockLists.Object);
```

## Common Patterns

### Mocking IPnPContext

```csharp
using Moq;
using PnP.Core.Model.SharePoint;
using PnP.Core.Services;

var mockContext = new Mock<IPnPContext>();
var mockWeb = new Mock<IWeb>();

// Setup basic context
mockContext.Setup(c => c.Web).Returns(mockWeb.Object);
mockContext.Setup(c => c.Uri).Returns(new Uri("https://contoso.sharepoint.com/sites/test"));
```

### Mocking List Operations

#### Get a List by Title

```csharp
var mockLists = new Mock<IListCollection>();
var mockList = new Mock<IList>();

// Setup list properties
mockList.Setup(l => l.Id).Returns(Guid.NewGuid());
mockList.Setup(l => l.Title).Returns("MyList");
mockList.Setup(l => l.ListExperience).Returns(ListExperience.NewExperience);

// Setup GetByTitle method (synchronous)
mockLists.Setup(l => l.GetByTitle("MyList", It.IsAny<Expression<Func<IList, object>>[]>()))
    .Returns(mockList.Object);

// Setup GetByTitleAsync method
mockLists.Setup(l => l.GetByTitleAsync("MyList", It.IsAny<Expression<Func<IList, object>>[]>()))
    .ReturnsAsync(mockList.Object);

mockWeb.Setup(w => w.Lists).Returns(mockLists.Object);
```

### Mocking List Items

#### Setup List Item Collection

```csharp
var mockItems = new Mock<IListItemCollection>();
var mockItem1 = new Mock<IListItem>();
var mockItem2 = new Mock<IListItem>();

// Setup item properties using indexer
mockItem1.Setup(i => i["Title"]).Returns("Item 1");
mockItem1.Setup(i => i["ID"]).Returns(1);
mockItem1.Setup(i => i.Id).Returns(1);

mockItem2.Setup(i => i["Title"]).Returns("Item 2");
mockItem2.Setup(i => i["ID"]).Returns(2);
mockItem2.Setup(i => i.Id).Returns(2);

// Create a list to back the collection
var itemsList = new List<IListItem> { mockItem1.Object, mockItem2.Object };

// Setup enumeration (for foreach loops)
mockItems.Setup(i => i.GetEnumerator()).Returns(itemsList.GetEnumerator());

// Setup collection properties
mockItems.Setup(i => i.Length).Returns(itemsList.Count);
mockItems.As<IEnumerable<IListItem>>().Setup(i => i.GetEnumerator()).Returns(itemsList.GetEnumerator());

// Setup list to return items
mockList.Setup(l => l.Items).Returns(mockItems.Object);
```

#### Adding Items

```csharp
var newMockItem = new Mock<IListItem>();

// Setup AddAsync to return the new item
mockItems.Setup(i => i.AddAsync(It.IsAny<Dictionary<string, object>>()))
    .ReturnsAsync(newMockItem.Object);

// Or with specific parameters
mockItems.Setup(i => i.AddAsync(It.Is<Dictionary<string, object>>(d =>
    d.ContainsKey("Title") && d["Title"].ToString() == "New Item")))
    .ReturnsAsync(newMockItem.Object);
```

### Mocking Async Load Operations

PnP SDK heavily uses async operations with `LoadAsync`:

```csharp
// Setup LoadAsync on list
mockList.Setup(l => l.LoadAsync(It.IsAny<Expression<Func<IList, object>>[]>()))
    .Returns(Task.CompletedTask);

// Setup LoadAsync on list items
mockList.Setup(l => l.LoadItemsAsync(It.IsAny<Expression<Func<IListItem, object>>[]>()))
    .Returns(Task.CompletedTask);

// Setup EnsurePropertiesAsync
mockList.Setup(l => l.EnsurePropertiesAsync(It.IsAny<Expression<Func<IList, object>>[]>()))
    .Returns(Task.CompletedTask);
```

### Mocking LINQ Queries with AsRequested()

PnP SDK uses `.AsRequested()` for property loading:

```csharp
using System.Linq.Expressions;

// Setup for property selection
mockList.Setup(l => l.LoadAsync(It.Is<Expression<Func<IList, object>>[]>(
    expressions => expressions.Any())))
    .Callback<Expression<Func<IList, object>>[]>(expressions =>
    {
        // Optionally inspect what properties are being requested
        // and set them up accordingly
    })
    .Returns(Task.CompletedTask);
```

### Mocking Search Operations

```csharp
var mockSearchResult = new Mock<ISearchResult>();
var mockSearchResults = new Mock<ISearchResultCollection>();

mockSearchResults.Setup(r => r.GetEnumerator())
    .Returns(new List<ISearchResult> { mockSearchResult.Object }.GetEnumerator());

mockContext.Setup(c => c.SearchAsync(It.IsAny<string>(), It.IsAny<SearchOptions>()))
    .ReturnsAsync(mockSearchResults.Object);
```

## Advanced Scenarios

### Mocking File Operations

```csharp
var mockFile = new Mock<IFile>();
var mockFolder = new Mock<IFolder>();

mockFile.Setup(f => f.Name).Returns("document.docx");
mockFile.Setup(f => f.ServerRelativeUrl).Returns("/sites/test/documents/document.docx");
mockFile.Setup(f => f.Length).Returns(1024);

// Setup file download
mockFile.Setup(f => f.GetContentAsync())
    .ReturnsAsync(new MemoryStream(Encoding.UTF8.GetBytes("file content")));

mockFolder.Setup(f => f.Files).Returns(new Mock<IFileCollection>().Object);
mockWeb.Setup(w => w.GetFileByServerRelativeUrlAsync(It.IsAny<string>()))
    .ReturnsAsync(mockFile.Object);
```

### Mocking Batching Operations

```csharp
var mockBatch = new Mock<IBatch>();

mockContext.Setup(c => c.NewBatch()).Returns(mockBatch.Object);
mockBatch.Setup(b => b.ExecuteAsync()).Returns(Task.CompletedTask);

// Setup batch operations
mockList.Setup(l => l.AddBatchAsync(It.IsAny<IBatch>(), It.IsAny<Dictionary<string, object>>()))
    .ReturnsAsync(mockItem.Object);
```

### Verifying Method Calls

Always verify that expected operations were called:

```csharp
// Verify a list was retrieved
mockLists.Verify(l => l.GetByTitleAsync("MyList", It.IsAny<Expression<Func<IList, object>>[]>()),
    Times.Once);

// Verify an item was added
mockItems.Verify(i => i.AddAsync(It.Is<Dictionary<string, object>>(d =>
    d["Title"].ToString() == "New Item")),
    Times.Once);

// Verify properties were loaded
mockList.Verify(l => l.LoadAsync(It.IsAny<Expression<Func<IList, object>>[]>()),
    Times.AtLeastOnce);
```

## Common Testing Patterns

### Pattern 1: Testing a Service Method That Retrieves List Items

```csharp
[TestMethod]
public async Task GetListItems_ReturnsCorrectItems()
{
    // Arrange
    var mockContext = new Mock<IPnPContext>();
    var mockWeb = new Mock<IWeb>();
    var mockLists = new Mock<IListCollection>();
    var mockList = new Mock<IList>();
    var mockItems = new Mock<IListItemCollection>();

    var item1 = new Mock<IListItem>();
    item1.Setup(i => i["Title"]).Returns("Test Item");
    var items = new List<IListItem> { item1.Object };

    mockItems.Setup(i => i.GetEnumerator()).Returns(items.GetEnumerator());
    mockList.Setup(l => l.Items).Returns(mockItems.Object);
    mockLists.Setup(l => l.GetByTitleAsync("TestList", It.IsAny<Expression<Func<IList, object>>[]>()))
        .ReturnsAsync(mockList.Object);
    mockWeb.Setup(w => w.Lists).Returns(mockLists.Object);
    mockContext.Setup(c => c.Web).Returns(mockWeb.Object);

    var service = new MySharePointService(mockContext.Object);

    // Act
    var result = await service.GetListItems("TestList");

    // Assert
    Assert.AreEqual(1, result.Count);
    Assert.AreEqual("Test Item", result[0].Title);
}
```

### Pattern 2: Testing a Service Method That Creates List Items

```csharp
[TestMethod]
public async Task CreateListItem_AddsItemSuccessfully()
{
    // Arrange
    var mockContext = new Mock<IPnPContext>();
    var mockWeb = new Mock<IWeb>();
    var mockLists = new Mock<IListCollection>();
    var mockList = new Mock<IList>();
    var mockItems = new Mock<IListItemCollection>();
    var createdItem = new Mock<IListItem>();

    createdItem.Setup(i => i.Id).Returns(123);

    mockItems.Setup(i => i.AddAsync(It.IsAny<Dictionary<string, object>>()))
        .ReturnsAsync(createdItem.Object);
    mockList.Setup(l => l.Items).Returns(mockItems.Object);
    mockLists.Setup(l => l.GetByTitleAsync("TestList", It.IsAny<Expression<Func<IList, object>>[]>()))
        .ReturnsAsync(mockList.Object);
    mockWeb.Setup(w => w.Lists).Returns(mockLists.Object);
    mockContext.Setup(c => c.Web).Returns(mockWeb.Object);

    var service = new MySharePointService(mockContext.Object);

    // Act
    var itemId = await service.CreateListItem("TestList", "New Title");

    // Assert
    Assert.AreEqual(123, itemId);
    mockItems.Verify(i => i.AddAsync(It.Is<Dictionary<string, object>>(d =>
        d["Title"].ToString() == "New Title")), Times.Once);
}
```

## Required NuGet Packages

Ensure your test project includes:

```xml
<PackageReference Include="Moq" Version="4.20.70" />
<PackageReference Include="PnP.Core" Version="1.x.x" />
<PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.x.x" />
<PackageReference Include="MSTest.TestAdapter" Version="3.x.x" />
<PackageReference Include="MSTest.TestFramework" Version="3.x.x" />
```

Or for xUnit:

```xml
<PackageReference Include="xunit" Version="2.x.x" />
<PackageReference Include="xunit.runner.visualstudio" Version="2.x.x" />
```

## Important Notes

1. **Interface-based mocking**: PnP Core SDK was specifically designed with an `IPnPContext` interface to enable mocking. Always use interfaces.

2. **Async everywhere**: Most PnP SDK operations are async. Use `.ReturnsAsync()` and `Task.CompletedTask` appropriately.

3. **Expression parameters**: Many PnP methods accept `Expression<Func<T, object>>[]` for property selection. Use `It.IsAny<>()` unless you need to verify specific properties are requested.

4. **Collection enumeration**: When mocking collections (`IListCollection`, `IListItemCollection`), implement both `GetEnumerator()` and the `IEnumerable<T>` interface for full compatibility.

5. **Verify behavior**: Always use `.Verify()` to ensure your code calls the expected PnP methods with correct parameters.

## Troubleshooting

### "Object reference not set to an instance of an object"

- Ensure all levels of the object hierarchy are mocked and wired up correctly
- Check that `.Returns()` is called for each property access in the chain

### "Sequence contains no elements"

- When mocking collections, ensure `GetEnumerator()` returns a valid enumerator
- Implement both generic and non-generic `IEnumerable` interfaces

### "Setup of async method is not awaited"

- Use `.ReturnsAsync()` instead of `.Returns(Task.FromResult())`
- Ensure test methods are marked `async Task`

### "Method cannot be mocked because it's not virtual/abstract"

- Verify you're mocking the interface (`IPnPContext`) not the concrete class (`PnPContext`)
- Check that the method exists on the interface, not just the implementation

## See Also

- [Common Moq Patterns](references/moq-patterns.md) - Additional Moq setup patterns
- [PnP Interface Reference](references/pnp-interfaces.md) - Complete interface hierarchy
