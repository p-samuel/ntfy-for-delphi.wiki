### ⚙️ Setup

NetHTTP is the default http component library. No need to setup. 

### 🛑 Limitations 

For product versions lower than 26 (Delphi 10.3), unfortunately, I could not find a solution to _**cancel long polling connections**_ with NetHTTP so that I could maintain retro-compatibility for Delphi 10.3 and lower. NetHTTP class was simply incomplete from product version 26 and lower and that was a shock to me. If you are using a product version lower or equal than 26 (10.3) you'll not be able to unsubscribe from topics unless you close and restart the application or service. The issue of canceling an on going request was only addressed in product version 27, where TNetHTTPRequest received these methods.  This [PR](https://github.com/hazzelnuts/ntfy-for-delphi/pull/33) has more information on that. 

### ✅ Recomended version
It's recommended using Delphi 12 or higher because Embarcadero has finally added a better support for long poll requests because of AI focused REST APIs. The subscription mechanism does not properly work in lower versions and you have to continuously check if connection is active by doing short poll (Poll=True, check the library).

### 👣 Compatibility

|    Operational System   |  Support |
|-------------------------|:--------:|
| Windows                 | ✔       |
| Linux                   | ✔       |
| MacOS                   | ✔       |
| Android                 | ✔       |
| IOS                     | ✔       |