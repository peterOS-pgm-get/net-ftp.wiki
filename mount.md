# Module `_G.ftp.mount`

net-ftp mount module

## Functions
| Signature | Return | Description |
|-----------|--------|-------------|
| [`mount(name: string, remote: string)`](#mount) | `boolean` | Mount an ftp file server as a local directory |
| [`unmount(name: string)`](#unmount) | `boolean` | Unmount and ftp file server |
| [`list()`](#list) | `string[]` | Get a list of all mounted ftp file servers |
| [`getMount(name: string)`](#getMount) | `table` | Gets the details about the named mount |

[`FTPMount`](FTPMount)

# Detail

## Functions

### `mount`
```lua
ftp.mount.mount(name: string, remote: string): boolean
```
Mount an ftp file server as a local directory under `/mnt/`
#### Parameters
- `name: string` - Local mount name
- `remote: string` - Remote URL
#### Returns
- `mounted: boolean`

---

### `unmount`
```lua
ftp.mount.unmount(name: string): boolean
```
Unmount and ftp file server
#### Parameters
- `name: string` - Local mount name
#### Returns
- `unmounted: boolean`

---

### `listMounts`
```lua
ftp.mount.listMounts(): string{}
```
Get a list of all mounted ftp file servers
#### Returns
- `mounts: string[]`

---

### `unmount`
```lua
ftp.mount.unmount(name: string): table
```
Gets the details about the named mount
#### Parameters
- `name: string` - Local mount name
#### Returns
- `mount: table?` - Mount details OR `nil` if no mount with name exists. See bellow for details

##### Table:
| Field | Type | Description |
|-------|------|-------------|
| `name` | `string` | Mount name |
| `domain` | `string` | Remote domain name |
| `root` | `string` | Remote root path |
| `con` | `FTPConnection` | Connection handle |

---