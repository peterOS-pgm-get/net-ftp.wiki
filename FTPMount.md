# Class: `FTPConnection`

Net-FTP

## Constructor: `_G.ftp.FTPMount(name: string, url: string)`
Create a new FTP mount

#### Parameters
- `name: string` - Mount name
- `url: string` - Mount remote url

## Fields
| Variable | Description |
|----------|-------------|
| `domain: string` | Mount domain name |
| `path: string` | Mount remote root path |
| `name: string` | Mount name |
| `lPath: string` | Local path *(Read Only)* |
| `con: FTPConnection` |  |

## Instance Functions
| Signature | Return | Description |
|-----------|--------|-------------|
| [`__init__(name: string, url: string)`](#__init__) | `nil` | **PACKAGE** Initializes the mount object |
| [`isConnected()`](#isConnected) | `boolean` | Returns if the mount is connected to the remote |
| [`_getDispPath(path: string)`](#_getDispPath) | `string` | **PROTECTED** Gets a display path for the path |
| [`exists(path: string)`](#exists) | `boolean` | Checks if a given file exists |
| [`open(path: string, mode: 'r'\|'w'\|'a')`](#open) | `Handle?, string?` | Open a remote file |
| [`delete(path: string)`](#delete) | `boolean` | Deletes a file on the remote |

## Classes

[`DBUserCredentials`](#DBUserCredentials)

# Detail

## Instance Functions

### `__init__`
```lua
FTPMount:__init__(name: string, url: string): nil
```
**PACKAGE**

Initializes the FTP mount object
#### Parameters
- `name: string` - Mount name
- `url: string` - Mount remote url

---

### `isConnected`
```lua
FTPMount:isConnected(): boolean
```
Returns if the mount is connected to the remote
#### Returns
- `connected: boolean`

---

### `_getDispPath`
```lua
FTPMount:_getDispPath(path: string): string
```
Returns if the mount is connected to the remote
#### Parameters
- `path: string` - Path from mount root
#### Returns
- `path: string` - Path from remote root

---

### `exists`
```lua
FTPMount:exists(path: string): boolean
```
Checks if a given file exists
#### Parameters
- `path: string` - Path from mount root
#### Returns
- `exists: boolean`

---

### `exists`
```lua
FTPMount:exists(path: string, mode: 'r'|'w'|'a'): boolean
```
Open a remote file
#### Parameters
- `path: string` - Path from mount root
- `mode: 'r'|'w'|'a'` - Open mode (See [`fs.open`](https://tweaked.cc/module/fs.html#v:open) for details about the mode)
#### Returns
- `handle: Handle?` - File Handle
- `error: string?` - Error message

---

### `deleted`
```lua
FTPMount:deleted(path: string): boolean
```
Deletes a file on the remote
#### Parameters
- `path: string` - Path from mount root
#### Returns
- `deleted: boolean`

---