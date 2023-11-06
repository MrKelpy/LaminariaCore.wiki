<hr>

# FileUtils `Public class`

## Description
This class provides a wide variety of methods for quick and easy writing/reading from files.

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `void` | [`AppendToFile`](#appendtofile)(`string` path, `string` data)<br>Appends a given line to the end of the file. |
| `void` | [`DumpToFile`](#dumptofile)(`string` path, `List`&lt;`string`&gt; data) |
| `void` | [`DumpToFileBinary`](#dumptofilebinary)(`string` path, `List`&lt;`string`&gt; data) |
| `void` | [`EnsurePath`](#ensurepath)(`string` path, `FileAttributes` pathType)<br>Ensures the existence of the given path, be it a directory or a file. |
| `List`&lt;`string`&gt; | [`ReadFromFile`](#readfromfile)(`string` path)<br>Reads all the lines from a file and returns them in the form of a list. |
| `List`&lt;`string`&gt; | [`ReadFromFileBinary`](#readfromfilebinary)(`string` path)<br>Reads the data in the specified filepath and returns it in the form of a list with<br>            all the values as strings. |

## Details
### Summary
This class provides a wide variety of methods for quick and easy writing/reading from files.

### Methods
#### EnsurePath
[*Source code*](https://github.com///blob//C#/LaminariaCore-General/utils/FileUtils.cs#L26)
```csharp
public static void EnsurePath(string path, FileAttributes pathType)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | path | The path to ensure the existence of |
| `FileAttributes` | pathType | Whether the path is a file or directory. If not specified, it will be automatically determined.<br>            This parameter accepts either a FileAttributes.Directory or FileAttributes.Normal type. |

##### Summary
Ensures the existence of the given path, be it a directory or a file.

#### DumpToFile
[*Source code*](https://github.com///blob//C#/LaminariaCore-General/utils/FileUtils.cs#L26)
```csharp
public static void DumpToFile(string path, List<string> data)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | path |   |
| `List`&lt;`string`&gt; | data |   |

#### AppendToFile
[*Source code*](https://github.com///blob//C#/LaminariaCore-General/utils/FileUtils.cs#L26)
```csharp
public static void AppendToFile(string path, string data)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | path | The filepath to append the data into |
| `string` | data | A string containing the line to write into the file. |

##### Summary
Appends a given line to the end of the file.

#### ReadFromFile
[*Source code*](https://github.com///blob//C#/LaminariaCore-General/utils/FileUtils.cs#L26)
```csharp
public static List<string> ReadFromFile(string path)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | path | The filepath to read the data from |

##### Summary
Reads all the lines from a file and returns them in the form of a list.

##### Returns
A list containing all the lines in the file

#### DumpToFileBinary
[*Source code*](https://github.com///blob//C#/LaminariaCore-General/utils/FileUtils.cs#L26)
```csharp
public static void DumpToFileBinary(string path, List<string> data)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | path |   |
| `List`&lt;`string`&gt; | data |   |

#### ReadFromFileBinary
[*Source code*](https://github.com///blob//C#/LaminariaCore-General/utils/FileUtils.cs#L26)
```csharp
public static List<string> ReadFromFileBinary(string path)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | path | The filepath to read the data from |

##### Summary
Reads the data in the specified filepath and returns it in the form of a list with
            all the values as strings.

##### Returns
The primitive values in a list of strings

<hr>

# NetworkUtils `Public class`

## Description
This class contains a bunch of useful methods for interacting with the network

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `string` | [`GetExternalIPAddress`](#getexternalipaddress)()<br>Returns the External IPv4 Address. |
| `string` | [`GetLocalIPAddress`](#getlocalipaddress)()<br>Returns the Local IPv4 Address. |
| `int` | [`GetNextAvailablePort`](#getnextavailableport)(`int` startingPort)<br>Determines the next available port based on a given starting port, up<br>            until port 65534. This is done by creating a TCP socket and trying to bind<br>            the port to the local IP Address. |
| `bool` | [`IsWifiConnected`](#iswificonnected)()<br>Checks if the current machine has internet connectivity. |

#### Private Static methods
| Returns | Name |
| --- | --- |
| `bool` | [`PortInUse`](#portinuse)(`int` port)<br>Checks if a port is open or not, by accessing the list of active TCP listeners<br>            and checking if any endpoint has the same port as the one we're checking. |

## Details
### Summary
This class contains a bunch of useful methods for interacting with the network

### Methods
#### GetExternalIPAddress
[*Source code*](https://github.com///blob//C#/LaminariaCore-General/utils/NetworkUtils.cs#L20)
```csharp
public static string GetExternalIPAddress()
```
##### Summary
Returns the External IPv4 Address.

##### Returns
A string containing the ip addr

#### GetLocalIPAddress
[*Source code*](https://github.com///blob//C#/LaminariaCore-General/utils/NetworkUtils.cs#L20)
```csharp
public static string GetLocalIPAddress()
```
##### Summary
Returns the Local IPv4 Address.

##### Returns
A string containing the ip addr

#### GetNextAvailablePort
[*Source code*](https://github.com///blob//C#/LaminariaCore-General/utils/NetworkUtils.cs#L20)
```csharp
public static int GetNextAvailablePort(int startingPort)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | startingPort | The port to start the binding checks on |

##### Summary
Determines the next available port based on a given starting port, up
            until port 65534. This is done by creating a TCP socket and trying to bind
            the port to the local IP Address.

##### Returns
Either the starting port or the next available port after it

#### PortInUse
[*Source code*](https://github.com///blob//C#/LaminariaCore-General/utils/NetworkUtils.cs#L20)
```csharp
private static bool PortInUse(int port)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | port | The port to check |

##### Summary
Checks if a port is open or not, by accessing the list of active TCP listeners
            and checking if any endpoint has the same port as the one we're checking.

##### Returns
Whether the port is open or not

#### IsWifiConnected
[*Source code*](https://github.com///blob//C#/LaminariaCore-General/utils/NetworkUtils.cs#L20)
```csharp
public static bool IsWifiConnected()
```
##### Summary
Checks if the current machine has internet connectivity.

##### Returns
True if it is, false if not, or an error occured.

<hr>

# PathUtils `Public class`

## Description
This class aims to provide a set of utilities to work with paths.


## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `bool` | [`EqualsPath`](#equalspath)(`string` path, `string` path2)<br>Compares two paths, and returns true if they are equal. |
| `string` | [`NormalizePath`](#normalizepath)(`string` path)<br>Normalizes a path, changing it to a common format.<br>            Every path should be formatted as such.: "path/to/directory" |

## Details
### Summary
This class aims to provide a set of utilities to work with paths.

### Methods
#### NormalizePath
[*Source code*](https://github.com///blob//C#/LaminariaCore-General/utils/PathUtils.cs#L19)
```csharp
public static string NormalizePath(string path)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | path | The path to normalize. |

##### Summary
Normalizes a path, changing it to a common format.
            Every path should be formatted as such.: "path/to/directory"

##### Returns
The normalized path.

#### EqualsPath
[*Source code*](https://github.com///blob//C#/LaminariaCore-General/utils/PathUtils.cs#L19)
```csharp
public static bool EqualsPath(string path, string path2)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | path | The target path, the one being called through the string |
| `string` | path2 | The target to compare the first path with |

##### Summary
Compares two paths, and returns true if they are equal.

##### Returns
Whether the paths are equal or not

<hr>

# ProcessUtils `Public class`

## Description
This class implements a bunch of methods to manipulate processes

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `Process` | [`CreateProcess`](#createprocess)(`string` java, `string` args, `string` workingDirectory)<br>Creates a Java jar process, redirecting its STDOUT and STDERR to process it. |
| `Process` | [`GetProcessById`](#getprocessbyid)(`int` id)<br>Gets a process object from its ID if it is still running. |
| `void` | [`KillProcessAndChildren`](#killprocessandchildren)(`Process` proc, `int` pid)<br>Kill a process and all of its children immediately. |

## Details
### Summary
This class implements a bunch of methods to manipulate processes

### Methods
#### KillProcessAndChildren
[*Source code*](https://github.com///blob//C#/LaminariaCore-General/utils/ProcessUtils.cs#L26)
```csharp
public static void KillProcessAndChildren(Process proc, int pid)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Process` | proc | The process where this method is being called from |
| `int` | pid | Process ID. |

##### Summary
Kill a process and all of its children immediately.

#### CreateProcess
[*Source code*](https://github.com///blob//C#/LaminariaCore-General/utils/ProcessUtils.cs#L26)
```csharp
public static Process CreateProcess(string java, string args, string workingDirectory)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | java | The java version path to run |
| `string` | args | The java args to run the jar with |
| `string` | workingDirectory | The working directory of the process |

##### Summary
Creates a Java jar process, redirecting its STDOUT and STDERR to process it.

##### Returns
The process started

#### GetProcessById
[*Source code*](https://github.com///blob//C#/LaminariaCore-General/utils/ProcessUtils.cs#L26)
```csharp
public static Process GetProcessById(int id)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | id | The ID of the process to get |

##### Summary
Gets a process object from its ID if it is still running.

##### Returns
The Process, if it is still running. Else, null

<hr>

# Utf8StringWriter `Internal class`

## Description
This class extends the functionality of the StringWriter class, defining its
            encoding in utf-8.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph LaminariaCore_General.utils
  LaminariaCore_General.utils.Utf8StringWriter[[Utf8StringWriter]]
  end
  subgraph System.IO
System.IO.StringWriter[[StringWriter]]
  end
System.IO.StringWriter --> LaminariaCore_General.utils.Utf8StringWriter
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Encoding` | [`Encoding`](#encoding) | `get` |

## Details
### Summary
This class extends the functionality of the StringWriter class, defining its
            encoding in utf-8.

### Inheritance
 - `StringWriter`

### Constructors
#### Utf8StringWriter
```csharp
public Utf8StringWriter()
```

### Properties
#### Encoding
```csharp
public override Encoding Encoding { get; }
```

<hr>

# XmlUtils `Public class`

## Description
This class offers a multitude of useful XML methods that make serializing, creating and
            reading XML easier. The type parameters used in this class need to be of a Serializable.

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `T` | [`DeserializeFromFile`](#deserializefromfile)(`string` filepath) |
| `T` | [`DeserializeFromString`](#deserializefromstring)(`string` str) |
| `void` | [`SerializeToFile`](#serializetofile)(`string` filepath, `object` obj) |
| `string` | [`SerializeToString`](#serializetostring)(`object` obj) |

## Details
### Summary
This class offers a multitude of useful XML methods that make serializing, creating and
            reading XML easier. The type parameters used in this class need to be of a Serializable.

### Methods
#### SerializeToString
[*Source code*](https://github.com///blob//C#/LaminariaCore-General/utils/XmlUtils.cs#L34)
```csharp
public static string SerializeToString<T>(object obj)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | obj |   |

#### SerializeToFile
[*Source code*](https://github.com///blob//C#/LaminariaCore-General/utils/XmlUtils.cs#L34)
```csharp
public static void SerializeToFile<T>(string filepath, object obj)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | filepath |   |
| `object` | obj |   |

#### DeserializeFromFile
[*Source code*](https://github.com///blob//C#/LaminariaCore-General/utils/XmlUtils.cs#L34)
```csharp
public static T DeserializeFromFile<T>(string filepath)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | filepath |   |

#### DeserializeFromString
[*Source code*](https://github.com///blob//C#/LaminariaCore-General/utils/XmlUtils.cs#L34)
```csharp
public static T DeserializeFromString<T>(string str)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | str |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)



