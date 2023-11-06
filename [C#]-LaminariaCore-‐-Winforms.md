<hr>

# AbstractBaseOperations `Public class`

## Description
This abstract class implements every method that is used by both the FileManager and Section classes,
            due to a similarity in functionality.

## Members
### Properties
#### Protected  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`OperationsTargetPath`](#operationstargetpath)<br>The target path to perform these operations on. This will act as the "root" of all operations. | `get, set` |
| `string` | [`RootPath`](#rootpath)<br>The root path of the file system. | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `string` | [`AddDocument`](#adddocument)(`string` documentName)<br>Adds a document into the current Section if it doesn't exist. |
| [`Section`](./laminariacore_winformscommon-Section) | [`AddSection`](#addsection)(`string` section)<br>Adds a new section (Directory) into the file system. |
| `string``[]` | [`GetAllDocuments`](#getalldocuments)()<br>Iterates over every item stemming from the relative root used, filters out the files<br>            and returns an array with their full paths. |
| [`Section`](./laminariacore_winformscommon-Section)`[]` | [`GetAllSections`](#getallsections)()<br>Recursively searches for every section in the file system, and returns an array containing them. |
| `string``[]` | [`GetAllTopLevelDocuments`](#getalltopleveldocuments)()<br>Iterates over every top level item in the operations target path and<br>            returns an array with their full paths. |
| [`Section`](./laminariacore_winformscommon-Section)`[]` | [`GetAllTopLevelSections`](#getalltoplevelsections)()<br>Searches for every top level section in the file system, and returns an array containing them. |
| `string``[]` | [`GetDocumentsNamed`](#getdocumentsnamed)(`string` filename)<br>Iterates over all the files stemming from the relative root and returns every name matched file. |
| `string` | [`GetFirstDocumentNamed`](#getfirstdocumentnamed)(`string` filename)<br>Iterates over all the files stemming from the relative root and returns the first name matched file. |
| [`Section`](./laminariacore_winformscommon-Section) | [`GetFirstSectionNamed`](#getfirstsectionnamed)(`string` name)<br>Gets all the sections (Directories) in the file system, and returns the first one with a matching name. |
| [`Section`](./laminariacore_winformscommon-Section)`[]` | [`GetSectionsNamed`](#getsectionsnamed)(`string` name)<br>Gets all the sections (Directories) in the file system, and returns the ones matching<br>            the specified name. |
| `void` | [`RemoveDocument`](#removedocument)(`string` documentName)<br>Deletes a document from within a section, based on its relative path. |
| `void` | [`RemoveSection`](#removesection)(`string` section)<br>Removes a section (Directory) from the file system. |

#### Private  methods
| Returns | Name |
| --- | --- |
| [`Section`](./laminariacore_winformscommon-Section) | [`<GetAllSections>b__11_0`](#getallsectionsb110)(`string` x) |
| [`Section`](./laminariacore_winformscommon-Section) | [`<GetAllTopLevelSections>b__12_0`](#getalltoplevelsectionsb120)(`string` x) |

## Details
### Summary
This abstract class implements every method that is used by both the FileManager and Section classes,
            due to a similarity in functionality.

### Constructors
#### AbstractBaseOperations
```csharp
internal AbstractBaseOperations(string operationsTargetPath)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | operationsTargetPath | @link{AbstractBaseOperations.OperationsTargetPath} |

##### Summary
Main constructor for the AbstractBaseOperations class. Defines the
            operations target path.

### Methods
#### AddSection
```csharp
public Section AddSection(string section)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | section | The relative path of the section, relative to the root. |

##### Summary
Adds a new section (Directory) into the file system.

##### Returns
The section that was just added

#### RemoveSection
```csharp
public void RemoveSection(string section)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | section | The relative path of the section, relative to the root. |

##### Summary
Removes a section (Directory) from the file system.

#### GetAllSections
```csharp
public Section GetAllSections()
```
##### Summary
Recursively searches for every section in the file system, and returns an array containing them.

##### Returns
A Section[] containing the Section objects representing the directories.

#### GetAllTopLevelSections
```csharp
public Section GetAllTopLevelSections()
```
##### Summary
Searches for every top level section in the file system, and returns an array containing them.

##### Returns
A Section[] containing the Section objects representing the directories.

#### GetSectionsNamed
```csharp
public Section GetSectionsNamed(string name)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | name | The name of the sections to search for. |

##### Summary
Gets all the sections (Directories) in the file system, and returns the ones matching
            the specified name.

##### Returns
A Section[] containing the objects representing each directory in the file system.

#### GetFirstSectionNamed
```csharp
public Section GetFirstSectionNamed(string name)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | name | The name of the sections to search for. |

##### Summary
Gets all the sections (Directories) in the file system, and returns the first one with a matching name.

##### Returns
A Section object representing the directory in the file system.

#### AddDocument
```csharp
public string AddDocument(string documentName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | documentName | The name of the document to add into the section |

##### Summary
Adds a document into the current Section if it doesn't exist.

##### Returns
The path of the document that was just added

#### RemoveDocument
```csharp
public void RemoveDocument(string documentName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | documentName | The name of the document to remove from the section |

##### Summary
Deletes a document from within a section, based on its relative path.

#### GetAllDocuments
```csharp
public string GetAllDocuments()
```
##### Summary
Iterates over every item stemming from the relative root used, filters out the files
            and returns an array with their full paths.

##### Returns
A string[] containing every file stemming down from the root

#### GetAllTopLevelDocuments
```csharp
public string GetAllTopLevelDocuments()
```
##### Summary
Iterates over every top level item in the operations target path and
            returns an array with their full paths.

##### Returns
A string[] containing every top level file at the target path

#### GetDocumentsNamed
```csharp
public string GetDocumentsNamed(string filename)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | filename | The filename to match with |

##### Summary
Iterates over all the files stemming from the relative root and returns every name matched file.

##### Returns
A string[] with all the files that matched the filename

#### GetFirstDocumentNamed
```csharp
public string GetFirstDocumentNamed(string filename)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | filename | The filename to match with |

##### Summary
Iterates over all the files stemming from the relative root and returns the first name matched file.

##### Returns
A string containing the full path of the first matched file

#### <GetAllSections>b__11_0
```csharp
private Section <GetAllSections>b__11_0(string x)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | x |   |

#### <GetAllTopLevelSections>b__12_0
```csharp
private Section <GetAllTopLevelSections>b__12_0(string x)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | x |   |

### Properties
#### OperationsTargetPath
```csharp
protected string OperationsTargetPath { get; set; }
```
##### Summary
The target path to perform these operations on. This will act as the "root" of all operations.

#### RootPath
```csharp
protected string RootPath { get; set; }
```
##### Summary
The root path of the file system.

<hr>

# FileManager `Public class`

## Description
This class implements an interface to interact with a program's file structure
            in a more convenient way.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph LaminariaCore_Winforms.common
  LaminariaCore_Winforms.common.FileManager[[FileManager]]
  end
  subgraph LaminariaCore_Winforms.common.abstraction
  LaminariaCore_Winforms.common.abstraction.AbstractBaseOperations[[AbstractBaseOperations]]
  end
LaminariaCore_Winforms.common.abstraction.AbstractBaseOperations --> LaminariaCore_Winforms.common.FileManager
```

## Details
### Summary
This class implements an interface to interact with a program's file structure
            in a more convenient way.

### Inheritance
 - [
`AbstractBaseOperations`
](./laminariacore_winformscommonabstraction-AbstractBaseOperations)

### Constructors
#### FileManager
```csharp
public FileManager(string root)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | root | The path to the root directory of the file system. |

##### Summary
Main constructor for the FileManager class. Sets the root path to the specified value.
            If not specified, use the AppData/.PROGRAM-NAME folder.

<hr>

# Section `Public class`

## Description
This class represents a Section inside the File System provided by the FileManager class. It can't
            be instantiated by the user, and will only be accessible through the FileManager.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph LaminariaCore_Winforms.common
  LaminariaCore_Winforms.common.Section[[Section]]
  end
  subgraph LaminariaCore_Winforms.common.abstraction
  LaminariaCore_Winforms.common.abstraction.AbstractBaseOperations[[AbstractBaseOperations]]
  end
LaminariaCore_Winforms.common.abstraction.AbstractBaseOperations --> LaminariaCore_Winforms.common.Section
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Name`](#name)<br>The section name. | `get, set` |
| `string` | [`SectionFullPath`](#sectionfullpath)<br>The full path for the section. | `get, set` |
| `string` | [`SimpleName`](#simplename)<br>The simplified name of the section. This is the name without the relative path. | `get` |

## Details
### Summary
This class represents a Section inside the File System provided by the FileManager class. It can't
            be instantiated by the user, and will only be accessible through the FileManager.

### Inheritance
 - [
`AbstractBaseOperations`
](./laminariacore_winformscommonabstraction-AbstractBaseOperations)

### Constructors
#### Section
```csharp
internal Section(string sectionPath, string root)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | sectionPath | The full path of the section. |
| `string` | root | The full root path of the filesystem |

##### Summary
Main constructor for the Section class. Takes in the root of the file system and the full
            path of the section.

### Properties
#### SectionFullPath
```csharp
public string SectionFullPath { get; set; }
```
##### Summary
The full path for the section.

#### Name
```csharp
public string Name { get; set; }
```
##### Summary
The section name.

#### SimpleName
```csharp
public string SimpleName { get; }
```
##### Summary
The simplified name of the section. This is the name without the relative path.

<hr>

# ControlExtensions `Public class`

## Description
This class is used to extend the functionality of every control in Windows Forms.

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `void` | [`ForceCache`](#forcecache)(`Control` self)<br>Force the caching of the original parent of the control. You're most likely doing something wrong if you're using this method. It shouldn't be<br>            used by you in 99% of the cases, but it's here for that 1%.<br>            If you're using this method, make sure you know what you're doing. |
| `bool` | [`IsCached`](#iscached)(`Control` self)<br>Checks whether the control is already contained in the cache. |
| `void` | [`SendToOriginal`](#sendtooriginal)(`Control` self)<br>Searches for the original parent of the control inside OriginalParentCache, and sets the control's<br>            parent back to it. |

## Details
### Summary
This class is used to extend the functionality of every control in Windows Forms.

### Methods
#### SendToOriginal
```csharp
public static void SendToOriginal(Control self)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Control` | self | The control the method is being called from |

##### Summary
Searches for the original parent of the control inside OriginalParentCache, and sets the control's
            parent back to it.

#### IsCached
```csharp
public static bool IsCached(Control self)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Control` | self | The control the method is being called from |

##### Summary
Checks whether the control is already contained in the cache.

##### Returns
Whether the control is cached or not.

#### ForceCache
```csharp
public static void ForceCache(Control self)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Control` | self | The control the method is being called from |

##### Summary
Force the caching of the original parent of the control. You're most likely doing something wrong if you're using this method. It shouldn't be
            used by you in 99% of the cases, but it's here for that 1%.
            If you're using this method, make sure you know what you're doing.
<hr>

# PanelExtensions `Public class`

## Description
This class implements methods to extend the functionality of Panels in Windows Forms.

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `void` | [`AddAllFrom`](#addallfrom)(`Panel` self, `Panel` targetPanel)<br>This extension method is used to add the contents from an external panel into<br>            the current panel. |
| `void` | [`SetAllFrom`](#setallfrom)(`Panel` self, `Panel` targetPanel)<br>Replaces all the controls from the current panel with the controls from the target panel. |

## Details
### Summary
This class implements methods to extend the functionality of Panels in Windows Forms.

### Methods
#### AddAllFrom
```csharp
public static void AddAllFrom(Panel self, Panel targetPanel)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Panel` | self | The panel the method is being called from |
| `Panel` | targetPanel | The panel to add the contents of |

##### Summary
This extension method is used to add the contents from an external panel into
            the current panel.

#### SetAllFrom
```csharp
public static void SetAllFrom(Panel self, Panel targetPanel)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Panel` | self | The panel the method is being called from |
| `Panel` | targetPanel | The panel to clone the contents of |

##### Summary
Replaces all the controls from the current panel with the controls from the target panel.

<hr>

# OriginalParentCache `Internal class`

## Description
This singleton internal class implements a cache that stores every control's original
            parent, so that the dynamic loading/unloading of active components can be managed smoothly.

## Members
### Methods
#### Internal  methods
| Returns | Name |
| --- | --- |
| `bool` | [`AddToCache`](#addtocache)(`Control` control)<br>Adds the specified control to the cache, in the form of a name:parent mapping. |
| `bool` | [`Contains`](#contains)(`string` name)<br>Checks if the specified control is cached. |
| `Control` | [`GetParentOf`](#getparentof)(`string` name)<br>Returns the parent of the specified control, as it was before it was added to the cache. |

## Details
### Summary
This singleton internal class implements a cache that stores every control's original
            parent, so that the dynamic loading/unloading of active components can be managed smoothly.

### Constructors
#### OriginalParentCache [1/2]
```csharp
private OriginalParentCache()
```

#### OriginalParentCache [2/2]
```csharp
private static OriginalParentCache()
```

### Fields
#### INSTANCE
```csharp
public static  INSTANCE
```
##### Summary
The instance used to access the class, since it is a singleton.

#### cache
```csharp
private  cache
```
##### Summary
The cache containing the original parents of every control.

### Methods
#### AddToCache
```csharp
internal bool AddToCache(Control control)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Control` | control | The control to add to the cache. |

##### Summary
Adds the specified control to the cache, in the form of a name:parent mapping.

##### Returns
Whether or not the control was successfully added to cache.

#### GetParentOf
```csharp
internal Control GetParentOf(string name)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | name | The name of the control to look for in the cache |

##### Summary
Returns the parent of the specified control, as it was before it was added to the cache.

##### Returns
The cached original parent for the specified name

#### Contains
```csharp
internal bool Contains(string name)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | name | The control name to check for in the cache. |

##### Summary
Checks if the specified control is cached.

##### Returns
Whether the control exists in the cache or not.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)








