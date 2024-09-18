### ⚙️ Setup

NetHTTP is the default sockets component library for this project. No need to setup. 

### 🛑 Limitations 

For product versions lower than 26 (Delphi 10.3) - Unfortunately, I could not find a solution to _**cancel the long polling connection**_ with NetHTTP for mantaining retro-compatibility on Delphi 10.3 and lower. NetHTTP class was simply incomplete from product version 26 and lower and that was a shock to me. If you are using a product version lower or equal than 26 (10.3) you'll not be able to unsubscribe from a topic unless you close and restart your application or service. The issue of canceling an on going request was only addressed in product version 27, where TNetHTTPRequest received these methods.  This [PR](https://github.com/hazzelnuts/ntfy-for-delphi/pull/33) has more information on that. 

### ✅ Recomended Delphi version
It's recommended using Delphi 12 or higher because Embarcadero has finally added a better support for http long poll requests because of AI focused REST APIs. The subscription mechanism does not properly work in lower versions and you have to continuously check if connection is active by doing short poll (Poll=True, check the library).

### 👣 Compatibility

|    Operational System   |  Support |
|-------------------------|:--------:|
| Windows                 | ✔       |
| Linux                   | ✔       |
| MacOS                   | ✔       |
| Android                 | ✔       |
| IOS                     | ✔       |