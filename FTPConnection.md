# Class: `FTPConnection`

Net-FTP

## Constructor: `_G.ftp.FTPConnection(url: string)`
Create a new DBConnector

#### Parameters
- `url: string` - Full URL of remote including domain and path

## Fields
| Variable | Description |
|----------|-------------|
| `domain: string` | Remote domain name |
| `root: string` | Remote root path |
| `active: boolean` | If the connection is currently active (connected) |

## Instance Functions
| Signature | Return | Description |
|-----------|--------|-------------|
| [`__init__(domain: string, root: string?)`](#__init__) | `nil` | **PACKAGE** Initializes the connection object |
| [`connect()`](#connect) | `boolean` | Connect to the remote |
| [`_fullPath(path: string)`](#_fullPath) | `string` | **PACKAGE** Get the full remote path |
| [`list(path: string)`](#list) | `boolean, string\|string[]` | Get the list of files and folders |
| [`check(path: string)`](#check) | `boolean, string` | Checks if a file or folder exists |
| [`delete(path: string)`](#delelte) | `boolean, string` | Delete a file on the remote |
| [`get(rPath: string, lPath: string)`](#get) | `boolean, string` | Gets a file from the remote and save locally |
| [`getRaw(path: string)`](#getRaw) | `boolean, string` | Gets a file from the remote and return contents |
| [`put(lPath: string, rPath: string)`](#put) | `boolean, string` | Sends a file to the remote by local path |
| [`putRaw(rPath: string, file: string)`](#putRaw) | `boolean, string` | Sends a file to the remote by contents |
| [`action(action: string, path: string)`](#action) | `boolean, string` | Performs an ftp action on the remote |

## Classes

[`DBUserCredentials`](#DBUserCredentials)

# Detail

## Instance Functions

### `__init__`
```lua
FTPConnection:__init__(domain: string, root: string?): nil
```
**PACKAGE**

Initializes the connection object
#### Parameters
- `domain: string` - Remote domain name
- `root: string?` - *(Optional)* Remote root path. Applied to all provided remote paths

---

### `connect`
```lua
FTPConnection:connect(): boolean
```
Connect to the remote
#### Returns
- `suc: boolean`

---

### `_fullPath`
```lua
FTPConnection:_fullPath(path: string): string
```
**PACKAGE**

Get the full remote path.
#### Parameters
- `path: string` - Remote path from connection root
#### Returns
- `path: string` - Full remote path including connection root path

---

### `list`
```lua
FTPConnection:list(path: string): boolean, string|string[]
```
Get the list of files and folders
#### Parameters
- `path: string` - Remote path from connection root
#### Returns
- `suc: boolean`
- `rsp: string|string[]` - Error message OR list of file and folder names

---

### `check`
```lua
FTPConnection:check(path: string): boolean, string|boolean
```
Checks if a file or folder exists
#### Parameters
- `path: string` - Remote path from connection root
#### Returns
- `suc: boolean`
- `rsp: string|boolean` - Error message OR if file or folder existed

---

### `delete`
```lua
FTPConnection:delete(path: string): boolean, string
```
Delete a file on the remote
#### Parameters
- `path: string` - Remote path from connection root
#### Returns
- `suc: boolean`
- `rsp: string` - Error message OR `""`

---

### `get`
```lua
FTPConnection:get(rPath: string, lPath: string): boolean, string
```
Get a file from the remote and save locally
#### Parameters
- `rPath: string` - Remote path from connection root
- `lPath: string` - Local path to save to
#### Returns
- `suc: boolean`
- `rsp: string` - Error message OR `""`

---

### `getRaw`
```lua
FTPConnection:getRaw(rPath: string): boolean, string
```
Get a file from the remote and return contents
#### Parameters
- `rPath: string` - Remote path from connection root
#### Returns
- `suc: boolean`
- `rsp: string` - Error message OR file contents

---

### `put`
```lua
FTPConnection:put(lPath: string, rPath: string): boolean, string
```
Gets a file from the remote and return contents
#### Parameters
- `lPath: string` - Local file path
- `rPath: string` - Remote path from connection root
#### Returns
- `suc: boolean`
- `rsp: string` - Error message OR `""`

---

### `putRaw`
```lua
FTPConnection:putRaw(rPath: string, file: string): boolean, string
```
Sends a file to the remote by local path
#### Parameters
- `rPath: string` - Remote path from connection root
- `file: string` - File contents
#### Returns
- `suc: boolean`
- `rsp: string` - Error message OR `""`

---

### `action`
```lua
FTPConnection:action(action: string, path: string): boolean, string|table|nil
```
Performs an ftp action on the remote
#### Parameters
- `action: string` - Action name
- `path: string` - Remote path from connection root
#### Returns
- `suc: boolean`
- `rsp: string|table|nil` - Error message OR action return

---