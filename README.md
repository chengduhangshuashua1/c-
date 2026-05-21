# C# IDE for Zed

This extension turns Zed into a practical C# and .NET IDE by bundling:

- C# language support powered by `tree-sitter-c-sharp`
- Roslyn LSP support for completion, diagnostics, navigation, inlay hints, rename, and code actions
- OmniSharp LSP support as an alternative language server
- .NET debugging support through [netcoredbg](https://github.com/Samsung/netcoredbg)

## Installation

### Development Installation

1. Install [rustup](https://rustup.rs/) and run `rustup default stable`.
2. Install the WASI target:

   ```sh
   rustup target add wasm32-wasip2
   ```

3. Build the extension:

   ```sh
   cargo build --target wasm32-wasip2 --release
   ```

4. Open Zed.
5. Open Extensions.
6. Click `Install Dev Extension`.
7. Select this repository directory.

### Windows grammar build cache

On Windows, Zed may fail dev-extension installation with:

```text
failed to compile grammar 'c_sharp'
failed to extract wasi-sdk archive: ... Can't unlink already-existing object: Permission denied
```

This is a Zed build-cache race while extracting `wasi-sdk`. Close Zed, remove the half-extracted cache, and reinstall the dev extension:

```powershell
Remove-Item "$env:LOCALAPPDATA\Zed\extensions\build\wasi-sdk-temp" -Recurse -Force -ErrorAction SilentlyContinue
Remove-Item "$env:LOCALAPPDATA\Zed\extensions\installed\netcoredbg" -Recurse -Force -ErrorAction SilentlyContinue
```

This repository also includes `grammars/c_sharp.wasm` so the grammar can be reused once Zed's build cache is healthy.

## Language Server

The extension registers two C# language servers:

- `roslyn`: default modern C# experience. It automatically downloads the `roslyn-language-server` NuGet package for your platform.
- `omnisharp`: compatibility fallback. It uses a local `OmniSharp` binary from `PATH` when available, otherwise downloads OmniSharp from GitHub releases.

You can override either server in Zed settings:

```json
{
  "lsp": {
    "roslyn": {
      "binary": {
        "path": "/path/to/Microsoft.CodeAnalysis.LanguageServer",
        "arguments": ["--stdio", "--autoLoadProjects"],
        "env": {}
      },
      "settings": {
        "csharp|inlay_hints.csharp_enable_inlay_hints_for_types": true
      }
    },
    "omnisharp": {
      "binary": {
        "path": "/path/to/OmniSharp",
        "arguments": ["-lsp"],
        "env": {}
      }
    }
  }
}
```

Roslyn settings are passed through to the language server. The extension enables useful C# inlay hints by default and disables Roslyn code lenses that currently show as unknown commands in Zed.

## Debugging

You can use the Debugger UI to add a configuration, or edit `.zed/debug.json` directly.

Launch a .NET application:

```json
[
  {
    "label": "Debug .NET App",
    "adapter": "netcoredbg",
    "request": "launch",
    "program": "${ZED_WORKTREE_ROOT}/src/MyApp/bin/Debug/net8.0/MyApp.dll",
    "cwd": "${ZED_WORKTREE_ROOT}/src/MyApp",
    "env": {
      "ASPNETCORE_ENVIRONMENT": "Development"
    },
    "build": {
      "command": "dotnet",
      "args": [
        "build",
        "${ZED_WORKTREE_ROOT}/src/MyApp/MyApp.csproj",
        "-p:Configuration=Debug"
      ]
    },
    "stopAtEntry": false,
    "justMyCode": true,
    "enableStepFiltering": true
  }
]
```

Attach to a running .NET process:

```json
{
  "label": "Attach .NET Process",
  "adapter": "netcoredbg",
  "request": "attach",
  "processId": 62177
}
```

The extension automatically downloads a compatible `netcoredbg` binary. You can override it in Zed settings:

```json
{
  "dap": {
    "netcoredbg": {
      "binary": "/path/to/netcoredbg",
      "args": []
    }
  }
}
```

On Unix-like systems, make sure a manually configured binary is executable.

## Recommended Zed Settings

```json
{
  "languages": {
    "CSharp": {
      "language_servers": ["roslyn", "omnisharp", "!..."],
      "format_on_save": "on"
    }
  }
}
```

Use only one C# language server at a time if diagnostics or completion appear duplicated.

## Why netcoredbg?

Microsoft's official .NET debugging libraries have historically had licensing restrictions for third-party IDEs. `netcoredbg` is an open-source Debug Adapter Protocol implementation that works well for editor integrations.

## Credits

This project combines the original `zed-netcoredbg` debugger extension with C# language-server and language-query behavior based on the official [zed-extensions/csharp](https://github.com/zed-extensions/csharp) extension.

## License

The original NetCoreDbg debugger extension code in this repository is licensed under the MIT License. C# language-server code and language query files adapted from `zed-extensions/csharp` are covered by that project's Apache-2.0 license. See `NOTICE` for attribution.
