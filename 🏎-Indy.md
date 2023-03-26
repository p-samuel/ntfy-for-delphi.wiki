### ⚙️ Switching to Indy

Indy is the open sourced internet sockets library bundled with Delphi. You can basically select either Indy or NetHTTP to handle the internet communication requests when publishing or subscribing. If you choose Indy, you'll be prompt to have the OpenSSL binaries in the same location where your executable is running. These binaries can be found at [Indy's public repository](https://github.com/IndySockets/OpenSSL-Binaries) or inside the [samples](https://github.com/hazzelnuts/ntfy-for-delphi/tree/main/sample/openssl) folder of this project.

### ⚒ Hand's on

- The first step is going at this location on your Delphi IDE.
> `Project > Options > Building > Delphi Compiler > Conditional Defines`

- Then add the `NTFY_HTTP_INDY` compiler directive there.
- Paste the openssl libs (the dlls) where your binary is.
- Ctrl + Alt + P + B to ensure everything all libs will be recompiled 

### 👣 Compatibility

Indy is great, but currently only supports Windows for this library. 

|    Operational System   |  Support |
|-------------------------|:--------:|
| Windows                 | ✔        |
| Linux                   | ❌       |
| MacOS                   | ❌       |
| Android                 | ❌       |
| IOS                     | ❌       |

