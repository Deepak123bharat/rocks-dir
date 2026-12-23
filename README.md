# rocks-dir

[![CI](https://github.com/Deepak123bharat/rocks-dir/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/Deepak123bharat/rocks-dir/actions/workflows/ci.yml)

Join and normalize pathnames and split URLs in Lua. The module works on strings and does not access the filesystem.

## Installation

With Lua 5.1 through 5.4 and LuaRocks, install the numbered release with

```sh
luarocks install rocks-dir
```

For the development branch, use `luarocks install --server=https://luarocks.org/dev rocks-dir`.

## Usage

```lua
local dir = require("rocks.dir")

print(dir.path("assets", "images", "logo.png"))  -- assets/images/logo.png
print(dir.normalize("src/./lib/../init.lua"))    -- src/init.lua

local protocol, path = dir.split_url("https://example.org/docs")
print(protocol, path)  -- https    example.org/docs
```

Normalization is lexical. It does not resolve symbolic links or check whether a file exists.

## Development

```sh
luarocks make rocks-dir-dev-1.rockspec
luarocks test rocks-dir-dev-1.rockspec
```

See the [changelog](CHANGELOG.md) for version history and the [release checklist](RELEASING.md) for publishing steps.

## License

[MIT](LICENSE). The path helpers are derived from [LuaRocks](https://github.com/luarocks/luarocks).
