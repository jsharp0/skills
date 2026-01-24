# PnP Core SDK Interface Reference

This document provides a reference for the main interfaces in the PnP Core SDK that you'll commonly need to mock.

## Core Interfaces

### IPnPContext

The root context interface for all PnP operations.

```csharp
public interface IPnPContext : IDisposable
{
    // Core properties
    Uri Uri { get; }
    IWeb Web { get; }
    ISite Site { get; }
    ITeam Team { get; }

    // Batch operations
    IBatch NewBatch();
    IBatch CurrentBatch { get; }

    // Execution
    Task ExecuteAsync();
    void Execute();

    // Clone and authentication
    IPnPContext Clone(Uri uri);
    IAuthenticationProvider AuthenticationProvider { get; }
}
```

**Common Setup:**
```csharp
var mockContext = new Mock<IPnPContext>();
mockContext.Setup(c => c.Uri).Returns(new Uri("https://contoso.sharepoint.com/sites/test"));
mockContext.Setup(c => c.Web).Returns(mockWeb.Object);
mockContext.Setup(c => c.Site).Returns(mockSite.Object);
```

### IWeb

Represents a SharePoint web (site).

```csharp
public interface IWeb : IDataModel<IWeb>, IQueryableDataModel
{
    // Core properties
    Guid Id { get; }
    string Title { get; set; }
    string Description { get; set; }
    string Url { get; }
    string ServerRelativeUrl { get; }

    // Collections
    IListCollection Lists { get; }
    IWebCollection Webs { get; }
    IFolderCollection Folders { get; }
    IFileCollection Files { get; }
    IContentTypeCollection ContentTypes { get; }
    IFieldCollection Fields { get; }

    // Navigation
    ISite Site { get; }
    IWeb ParentWeb { get; }
    IWeb RootWeb { get; }

    // Methods
    Task<IWeb> GetAsync(params Expression<Func<IWeb, object>>[] selectors);
    Task LoadAsync(params Expression<Func<IWeb, object>>[] selectors);
    Task<IFolder> GetFolderByServerRelativeUrlAsync(string serverRelativeUrl);
    Task<IFile> GetFileByServerRelativeUrlAsync(string serverRelativeUrl);
}
```

**Common Setup:**
```csharp
var mockWeb = new Mock<IWeb>();
mockWeb.Setup(w => w.Id).Returns(Guid.NewGuid());
mockWeb.Setup(w => w.Title).Returns("Test Site");
mockWeb.Setup(w => w.Url).Returns("https://contoso.sharepoint.com/sites/test");
mockWeb.Setup(w => w.Lists).Returns(mockLists.Object);
```

### ISite

Represents a SharePoint site collection.

```csharp
public interface ISite : IDataModel<ISite>, IQueryableDataModel
{
    // Core properties
    Guid Id { get; }
    string Url { get; }
    Guid GroupId { get; }

    // Webs
    IWeb RootWeb { get; }
    IWebCollection AllWebs { get; }

    // Features
    IFeatureCollection Features { get; }

    // Methods
    Task<ISite> GetAsync(params Expression<Func<ISite, object>>[] selectors);
    Task LoadAsync(params Expression<Func<ISite, object>>[] selectors);
}
```

**Common Setup:**
```csharp
var mockSite = new Mock<ISite>();
mockSite.Setup(s => s.Id).Returns(Guid.NewGuid());
mockSite.Setup(s => s.Url).Returns("https://contoso.sharepoint.com/sites/test");
mockSite.Setup(s => s.RootWeb).Returns(mockRootWeb.Object);
```

## List Interfaces

### IListCollection

Collection of lists in a web.

```csharp
public interface IListCollection : IDataModelCollection<IList>, IQueryableDataModel
{
    // Get operations
    IList GetByTitle(string title, params Expression<Func<IList, object>>[] selectors);
    Task<IList> GetByTitleAsync(string title, params Expression<Func<IList, object>>[] selectors);

    IList GetById(Guid id, params Expression<Func<IList, object>>[] selectors);
    Task<IList> GetByIdAsync(Guid id, params Expression<Func<IList, object>>[] selectors);

    // Add operations
    IList Add(string title, ListTemplateType templateType);
    Task<IList> AddAsync(string title, ListTemplateType templateType);

    // Batch operations
    Task<IList> AddBatchAsync(IBatch batch, string title, ListTemplateType templateType);
}
```

**Common Setup:**
```csharp
var mockLists = new Mock<IListCollection>();
mockLists.Setup(l => l.GetByTitleAsync("Documents", It.IsAny<Expression<Func<IList, object>>[]>()))
    .ReturnsAsync(mockDocumentsList.Object);
mockLists.Setup(l => l.GetByIdAsync(listGuid, It.IsAny<Expression<Func<IList, object>>[]>()))
    .ReturnsAsync(mockList.Object);
```

### IList

Represents a SharePoint list or library.

```csharp
public interface IList : IDataModel<IList>, IQueryableDataModel
{
    // Core properties
    Guid Id { get; }
    string Title { get; set; }
    string Description { get; set; }
    int ItemCount { get; }
    ListTemplateType TemplateType { get; }
    ListExperience ListExperience { get; }
    bool Hidden { get; set; }
    bool EnableVersioning { get; set; }

    // Collections
    IListItemCollection Items { get; }
    IContentTypeCollection ContentTypes { get; }
    IFieldCollection Fields { get; }
    IViewCollection Views { get; }

    // Special folders (for document libraries)
    IFolder RootFolder { get; }

    // Methods
    Task LoadAsync(params Expression<Func<IList, object>>[] selectors);
    Task<IList> GetAsync(params Expression<Func<IList, object>>[] selectors);
    Task LoadItemsAsync(params Expression<Func<IListItem, object>>[] selectors);
    Task<IListItem> GetItemByIdAsync(int id, params Expression<Func<IListItem, object>>[] selectors);
    Task UpdateAsync();
    Task DeleteAsync();

    // Recycle
    Task<Guid> RecycleAsync();
}
```

**Common Setup:**
```csharp
var mockList = new Mock<IList>();
mockList.Setup(l => l.Id).Returns(Guid.NewGuid());
mockList.Setup(l => l.Title).Returns("Documents");
mockList.Setup(l => l.ItemCount).Returns(10);
mockList.Setup(l => l.TemplateType).Returns(ListTemplateType.DocumentLibrary);
mockList.Setup(l => l.Items).Returns(mockItems.Object);
mockList.Setup(l => l.LoadAsync(It.IsAny<Expression<Func<IList, object>>[]>()))
    .Returns(Task.CompletedTask);
```

### IListItemCollection

Collection of list items.

```csharp
public interface IListItemCollection : IDataModelCollection<IListItem>, IQueryableDataModel
{
    // Add operations
    IListItem Add(Dictionary<string, object> values);
    Task<IListItem> AddAsync(Dictionary<string, object> values);

    // Batch add
    IListItem AddBatch(IBatch batch, Dictionary<string, object> values);
    Task<IListItem> AddBatchAsync(IBatch batch, Dictionary<string, object> values);

    // Get operations
    Task<IListItem> GetByIdAsync(int id, params Expression<Func<IListItem, object>>[] selectors);
}
```

**Common Setup:**
```csharp
var mockItems = new Mock<IListItemCollection>();
var itemsList = new List<IListItem> { item1.Object, item2.Object };

mockItems.Setup(i => i.GetEnumerator()).Returns(itemsList.GetEnumerator());
mockItems.Setup(i => i.Length).Returns(itemsList.Count);
mockItems.As<IEnumerable<IListItem>>()
    .Setup(i => i.GetEnumerator())
    .Returns(itemsList.GetEnumerator());

mockItems.Setup(i => i.AddAsync(It.IsAny<Dictionary<string, object>>()))
    .ReturnsAsync(newItem.Object);
```

### IListItem

Represents a SharePoint list item.

```csharp
public interface IListItem : IDataModel<IListItem>, IQueryableDataModel
{
    // Core properties
    int Id { get; }
    string Title { get; set; }

    // Indexer for field access
    object this[string key] { get; set; }

    // Parent references
    IList Parent { get; }

    // Methods
    Task UpdateAsync();
    Task<IBatchSingleResult<BatchResultValue<bool>>> UpdateBatchAsync(IBatch batch);
    Task DeleteAsync();
    Task<Guid> RecycleAsync();
    Task<IListItem> GetAsync(params Expression<Func<IListItem, object>>[] selectors);
    Task LoadAsync(params Expression<Func<IListItem, object>>[] selectors);

    // System update (bypass event receivers)
    Task SystemUpdateAsync();

    // Version management
    Task<IListItemVersionCollection> GetVersionsAsync();
}
```

**Common Setup:**
```csharp
var mockItem = new Mock<IListItem>();
mockItem.Setup(i => i.Id).Returns(1);
mockItem.Setup(i => i["ID"]).Returns(1);
mockItem.Setup(i => i["Title"]).Returns("Test Item");
mockItem.Setup(i => i["Status"]).Returns("Active");
mockItem.Setup(i => i.UpdateAsync()).Returns(Task.CompletedTask);
mockItem.Setup(i => i.DeleteAsync()).Returns(Task.CompletedTask);
```

## File and Folder Interfaces

### IFile

Represents a file in SharePoint.

```csharp
public interface IFile : IDataModel<IFile>, IQueryableDataModel
{
    // Properties
    string Name { get; }
    string ServerRelativeUrl { get; }
    long Length { get; }
    DateTime TimeCreated { get; }
    DateTime TimeLastModified { get; }
    string Title { get; set; }
    Guid UniqueId { get; }

    // Parent
    IFolder ParentFolder { get; }
    IListItem ListItemAllFields { get; }

    // Methods
    Task<Stream> GetContentAsync();
    Task PublishAsync(string comment);
    Task UnpublishAsync(string comment);
    Task CheckOutAsync();
    Task CheckInAsync(string comment, CheckinType checkinType);
    Task RecycleAsync();
    Task DeleteAsync();
}
```

**Common Setup:**
```csharp
var mockFile = new Mock<IFile>();
mockFile.Setup(f => f.Name).Returns("document.docx");
mockFile.Setup(f => f.ServerRelativeUrl).Returns("/sites/test/Shared Documents/document.docx");
mockFile.Setup(f => f.Length).Returns(2048);
mockFile.Setup(f => f.GetContentAsync())
    .ReturnsAsync(new MemoryStream(Encoding.UTF8.GetBytes("content")));
```

### IFolder

Represents a folder in SharePoint.

```csharp
public interface IFolder : IDataModel<IFolder>, IQueryableDataModel
{
    // Properties
    string Name { get; }
    string ServerRelativeUrl { get; }
    Guid UniqueId { get; }
    int ItemCount { get; }

    // Collections
    IFolderCollection Folders { get; }
    IFileCollection Files { get; }

    // Parent
    IFolder ParentFolder { get; }
    IListItem ListItemAllFields { get; }

    // Methods
    Task<IFolder> EnsureFolderAsync(string folderRelativeUrl);
    Task DeleteAsync();
    Task RecycleAsync();
}
```

**Common Setup:**
```csharp
var mockFolder = new Mock<IFolder>();
mockFolder.Setup(f => f.Name).Returns("SubFolder");
mockFolder.Setup(f => f.ServerRelativeUrl).Returns("/sites/test/Shared Documents/SubFolder");
mockFolder.Setup(f => f.Files).Returns(mockFileCollection.Object);
mockFolder.Setup(f => f.Folders).Returns(mockFolderCollection.Object);
```

## Field and Content Type Interfaces

### IField

Represents a field (column) definition.

```csharp
public interface IField : IDataModel<IField>, IQueryableDataModel
{
    // Properties
    Guid Id { get; }
    string InternalName { get; }
    string Title { get; set; }
    string TypeAsString { get; }
    FieldType FieldTypeKind { get; }
    bool Required { get; set; }
    bool Hidden { get; set; }
    string DefaultValue { get; set; }

    // Methods
    Task UpdateAsync();
    Task DeleteAsync();
}
```

### IContentType

Represents a content type.

```csharp
public interface IContentType : IDataModel<IContentType>, IQueryableDataModel
{
    // Properties
    string StringId { get; }
    string Id { get; }
    string Name { get; set; }
    string Description { get; set; }
    string Group { get; set; }
    bool Hidden { get; set; }

    // Collections
    IFieldLinkCollection FieldLinks { get; }

    // Methods
    Task UpdateAsync();
    Task DeleteAsync();
}
```

## Search Interfaces

### ISearchResult

Represents a single search result.

```csharp
public interface ISearchResult
{
    // Properties
    string Title { get; }
    string Path { get; }
    string Author { get; }
    DateTime Created { get; }
    DateTime LastModifiedTime { get; }
    int Rank { get; }

    // Indexer for custom properties
    object this[string propertyName] { get; }
}
```

### ISearchResultCollection

Collection of search results.

```csharp
public interface ISearchResultCollection : IEnumerable<ISearchResult>
{
    int TotalRows { get; }
    int RowCount { get; }
    Dictionary<string, object> QueryRules { get; }
}
```

**Common Setup:**
```csharp
var mockSearchResult = new Mock<ISearchResult>();
mockSearchResult.Setup(r => r.Title).Returns("Document Title");
mockSearchResult.Setup(r => r.Path).Returns("https://contoso.sharepoint.com/sites/test/document.docx");

var results = new List<ISearchResult> { mockSearchResult.Object };
var mockSearchResults = new Mock<ISearchResultCollection>();
mockSearchResults.Setup(r => r.GetEnumerator()).Returns(results.GetEnumerator());
mockSearchResults.Setup(r => r.TotalRows).Returns(1);
```

## Batch Interfaces

### IBatch

Represents a batch of operations.

```csharp
public interface IBatch
{
    Guid Id { get; }
    bool Executed { get; }
    int RequestCount { get; }

    Task ExecuteAsync();
    void Execute();

    Task<IBatchResult> ExecuteAsync(bool throwOnError);
}
```

**Common Setup:**
```csharp
var mockBatch = new Mock<IBatch>();
mockBatch.Setup(b => b.Id).Returns(Guid.NewGuid());
mockBatch.Setup(b => b.ExecuteAsync()).Returns(Task.CompletedTask);
mockBatch.Setup(b => b.Executed).Returns(true);
```

## User and Group Interfaces

### ISharePointUser

Represents a SharePoint user.

```csharp
public interface ISharePointUser : IDataModel<ISharePointUser>
{
    int Id { get; }
    string LoginName { get; }
    string Title { get; }
    string Email { get; }
    bool IsSiteAdmin { get; set; }
    PrincipalType PrincipalType { get; }
}
```

### ISharePointGroup

Represents a SharePoint group.

```csharp
public interface ISharePointGroup : IDataModel<ISharePointGroup>
{
    int Id { get; }
    string Title { get; set; }
    string Description { get; set; }
    bool OnlyAllowMembersViewMembership { get; set; }

    ISharePointUserCollection Users { get; }

    Task<ISharePointUser> AddUserAsync(string loginName);
    Task RemoveUserAsync(string loginName);
}
```

## Permission Interfaces

### IRoleDefinition

Represents a permission level.

```csharp
public interface IRoleDefinition : IDataModel<IRoleDefinition>
{
    int Id { get; }
    string Name { get; set; }
    string Description { get; set; }
    BasePermissions BasePermissions { get; }

    Task UpdateAsync();
    Task DeleteAsync();
}
```

### IRoleAssignment

Represents a role assignment (user/group with permission level).

```csharp
public interface IRoleAssignment : IDataModel<IRoleAssignment>
{
    int PrincipalId { get; }
    IRoleDefinitionCollection RoleDefinitions { get; }

    Task DeleteAsync();
}
```

## Common Interface Patterns

### IDataModel<T>

Base interface for all PnP model objects.

```csharp
public interface IDataModel<T>
{
    bool IsPropertyAvailable(string propertyName);
    void SetSystemProperty(string propertyName, object value);
    object GetSystemProperty(string propertyName);
}
```

### IQueryableDataModel

Interface for objects that support querying.

```csharp
public interface IQueryableDataModel
{
    Task LoadAsync(params Expression<Func<T, object>>[] selectors);
    Task<T> GetAsync(params Expression<Func<T, object>>[] selectors);
    Task EnsurePropertiesAsync(params Expression<Func<T, object>>[] selectors);
}
```

### IDataModelCollection<T>

Base interface for collections.

```csharp
public interface IDataModelCollection<T> : IEnumerable<T>
{
    int Length { get; }
    int Count { get; }
    T this[int index] { get; }
}
```

## Quick Reference: Interface Hierarchy

```
IPnPContext
├── Web (IWeb)
│   ├── Lists (IListCollection)
│   │   └── IList
│   │       ├── Items (IListItemCollection)
│   │       │   └── IListItem
│   │       ├── Fields (IFieldCollection)
│   │       │   └── IField
│   │       └── ContentTypes (IContentTypeCollection)
│   │           └── IContentType
│   ├── Folders (IFolderCollection)
│   │   └── IFolder
│   │       ├── Files (IFileCollection)
│   │       │   └── IFile
│   │       └── Folders (nested)
│   └── Users (ISharePointUserCollection)
│       └── ISharePointUser
├── Site (ISite)
│   ├── RootWeb (IWeb)
│   └── Features (IFeatureCollection)
│       └── IFeature
└── Team (ITeam)
    ├── Channels (ITeamChannelCollection)
    │   └── ITeamChannel
    └── Members (ITeamUserCollection)
        └── ITeamUser
```

## Namespace Organization

```csharp
using PnP.Core.Services;          // IPnPContext, IBatch
using PnP.Core.Model.SharePoint;  // IWeb, IList, IListItem, IFile, IFolder
using PnP.Core.Model.Security;    // ISharePointUser, ISharePointGroup, IRoleDefinition
using PnP.Core.Model.Teams;       // ITeam, ITeamChannel
using PnP.Core.QueryModel;        // Expression support
```
