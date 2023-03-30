### ⚙️ Setup

NetHTTP is the default sockets component library for this project. No need to setup. 

### 🛑 Limitations

Unfortunately, I could not find a solution to _**cancel the long polling connection**_ with NetHTTP for mantaining retro-compatibility on Delphi 10.3 and lower. NetHTTP class was simply incomplete from product version 26 and lower and that was a shock to me. If you are using a product version lower or equal than 26 (10.3) you'll not be able to unsubscribe from a topic unless you close and restart your application or service. The issue of canceling a request on going was only solved in product version 27, where TNetHTTPRequest received these methods.  This [PR](https://github.com/hazzelnuts/ntfy-for-delphi/pull/33) has more information on that.

### 📵 Android background and foreground services

After Android Oreo, Google introduced some background limitations. Checkout more about this on this question documented on Stack Overflow:

> [How to make android app to always run in the background](https://stackoverflow.com/questions/34573109/how-to-make-an-android-app-to-always-run-in-background)

### 👣 Compatibility

|    Operational System   |  Support |
|-------------------------|:--------:|
| Windows                 | ✔       |
| Linux                   | ✔       |
| MacOS                   | ✔       |
| Android                 | ✔       |
| IOS                     | ✔       |