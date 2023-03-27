### ⚙️ Setup

NetHTTP is the default sockets component library for this project. No need to setup. 

### 🛑 Limitations

Unfortunately, I could not find a solution to cancel the long polling connection with NetHTTP for mantaining retro-compatibility. NetHTTP class was simply incomplete from product version 26 to 27 and that was a shock to me. If you are using a product version lower or equal than 26 (10.3) you'll not be able to unsubscribe from a topic unless you close and restart your application or service.

This [PR](https://github.com/hazzelnuts/ntfy-for-delphi/pull/33) has more information on the process and great adventures I've passed implementing NetHTTP because of this great easter egg I found on this class.

### 👣 Compatibility

|    Operational System   |  Support |
|-------------------------|:--------:|
| Windows                 | ✔       |
| Linux                   | ✔       |
| MacOS                   | ✔       |
| Android                 | ✔       |
| IOS                     | ✔       |