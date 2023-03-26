### ⚙️ Setup

Indy is the open sourced internet sockets library bundled with Delphi. You can basically select either Indy or NetHTTP to handle the internet communication requests when publishing or subscribing. If you choose Indy, you'll be prompt to have the OpenSSL binaries in the same location where your executable is running. These binaries can be found at Indy's public repository or inside the samples folder of this project.

### 1️⃣ Project's compiler directive

The first step you'll have to do is going at this location on your Delphi IDE.

`Project > Options > Building > Delphi Compiler > Conditional Defines`

Then add the `NTFY_HTTP_INDY` compiler directive there.

### 2️⃣ The DLLs

Paste the openssl libs (the dlls) where your binary is.

After this your are done!

### 3️⃣ Recompile

Yes, press Ctrl + Alt + P + B to ensure everything will be working correctly

### ⚠️ Limitations

Indy is great, but currently only supports Windows for this library. 

|    Operational System   |  Support |
|-------------------------|:--------:|
| Windows                 | ✔        |
| Linux                   | ❌       |
| MacOS                   | ❌       |
| Android                 | ❌       |
| IOS                     | ❌       |

