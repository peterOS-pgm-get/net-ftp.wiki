# Module `_G.ftp`

net-ftp module

## Functions
| Signature | Return | Description |
|-----------|--------|-------------|
| [`setup()`](#setup) | `nil` | Setup net-ftp module |
| [`send(lFile: string, dest: string\|NetAddress, rFile: string)`](#send) | `boolean, string` | Send a file to the remote by local path |
| [`sendRaw(file: string, dest: string\|NetAddress, rFile: string)`](#sendRaw) | `boolean, string` | Send a file to the remote by contents |
| [`request(rFile: string, remote: NetAddress\|string, lFile: string)`](#request) | `boolean, string` | Requests a file from remote and saves it to a local file |
| [`requestRaw(rFile: string, remote: NetAddress\|string)`](#requestRaw) | `boolean, string` | Requests a file from remote and return it's content |
| [`check(rFile: string, remote: NetAddress\|string)`](#check) | `boolean, string\|boolean` | Check if a file exists on the remote |
| [`list(rRoot: string, remote: NetAddress\|string)`](#list) | `boolean, string\|string[]` | List files and folders on remote |
| [`delete(rFile: string, remote: NetAddress\|string)`](#delete) | `boolean, string` | Delete a file on the remote |
| [`action(action: string, rFile: string, remote: NetAddress\|string)`](#action) | `boolean, string\|table\|nil` | Performs an FTP action on the remote |
| [`host()`](#host) | `boolean` | Start an FTP file server on this device using config file |
| [`closeHost()`](#closeHost) | `nil` | Close the FTP host |
| [`getHandlerId()`](#getHandlerId) | `integer` | Gets the network message handler ID |
| [`connect(url: string)`](#connect) | `FTPConnection` | Connect to a remote file server |
| [`FTPConnection(url: string)`](FTPConnection#constructor) | `FTPConnection` | Create a new FTP Connection |
| [`FTPMount(name: string, url: string)`](FTPMount#constructor) | `FTPMount` | Create a new FTP mount |

## Variables
| Variable | Description |
|----------|-------------|
| `isSetup: boolean` | If the package has been setup yet |

## Pacakge

[`ftp.mount`](mount)

## Classes

[`FTPConnection`](FTPConnection)

# Detail

## Functions

### `setup`
```lua
ftp.setup(): nil
```
Setup net-ftp module

---

### `send`
```lua
ftp.send(lFile: string, dest: string|NetAddress, rFile: string): boolean, string
```
Send a file to the remote by local path
#### Parameters
- `lFile: string` - Local file path
- `dest: string|NetAddress` - Remote domain name or IP address
- `rFile: string` - Remote file path
#### Returns
- `suc: boolean` - If the file was sent successfully
- `error: string` - Error description OR `""`

---

### `sendRaw`
```lua
ftp.sendRaw(file: string, dest: string|NetAddress, rFile: string): boolean, string
```
Send a file to the remote by contents
#### Parameters
- `file: string` - File contents
- `dest: string|NetAddress` - Remote domain name or IP address
- `rFile: string` - Remote file path
#### Returns
- `suc: boolean` - If the file was sent successfully
- `error: string` - Error description OR `""`

---

### `request`
```lua
ftp.request(rFile: string, remote: string|NetAddress, lFile: string): boolean, string
```
Requests a file from remote and saves it to a local file
#### Parameters
- `rFile: string` - Remote file path
- `dest: string|NetAddress` - Remote domain name or IP address
- `lFile: string` - Local file path
#### Returns
- `suc: boolean` - If the file was gotten successfully
- `error: string` - Error description OR `""`

---

### `requestRaw`
```lua
ftp.requestRaw(rFile: string, remote: string|NetAddress): boolean, string
```
Requests a file from remote and saves it to a local file
#### Parameters
- `rFile: string` - Remote file path
- `dest: string|NetAddress` - Remote domain name or IP address
#### Returns
- `suc: boolean` - If the file was gotten successfully
- `rsp: string` - Error description OR file contents as single string

---

### `check`
```lua
ftp.check(rFile: string, remote: string|NetAddress): boolean, string
```
Check if a file exists on the remote
#### Parameters
- `rFile: string` - Remote file path
- `dest: string|NetAddress` - Remote domain name or IP address
#### Returns
- `suc: boolean` - If the file was checked successfully
- `rsp: string|boolean` - Error description OR if the file existed on remote

---

### `list`
```lua
ftp.list(rRoot: string, remote: string|NetAddress): boolean, string|string[]
```
List files and folders on remote
#### Parameters
- `rRoot: string` - Remote root path
- `dest: string|NetAddress` - Remote domain name or IP address
#### Returns
- `suc: boolean` - If the files were listed successfully
- `rsp: string|string[]` - Error description OR list of files at path

---

### `delete`
```lua
ftp.delete(rFile: string, remote: string|NetAddress): boolean, string
```
Delete a file on the remote
#### Parameters
- `rFile: string` - Remote file path
- `dest: string|NetAddress` - Remote domain name or IP address
#### Returns
- `suc: boolean` - If the file was deleted successfully
- `error: string` - Error description OR `""`

---

### `action`
```lua
ftp.action(action: string, rFile: string, remote: string|NetAddress): boolean, string|table|nil
```
Performs an FTP action on the remote
#### Parameters
- `action: string` - FTP action name
- `rFile: string` - Remote file path
- `dest: string|NetAddress` - Remote domain name or IP address
#### Returns
- `suc: boolean` - If the action was performed successfully
- `rsp: string` - Error description OR action response

---

### `host`
```lua
ftp.host(): boolean
```
Start an FTP file server on this device using config file
#### Returns
- `open: boolean` - If the server was started

---

### `closeHost`
```lua
ftp.closeHost(): nil
```
Close the FTP host

---

### `getHandlerId`
```lua
ftp.getHandlerId(): integer
```
Gets the network message handler ID. For debug purposes
#### Returns
- `handlerID: integer` - network message handler ID

---

### `connect`
```lua
ftp.connect(url: string): FTPConnection
```
Connect to a remote file server
#### Parameters
- `url: string` - Full URL of remote including domain and path
#### Returns
- `con: FTPConnection` - Connection object

---