## Requirements

- Java JRE 17 or newer (version with Java 8 will be available later)
- Open.GLES 2.0 **or** 3.0 compatible graphics
- At least 300MB free disk space
- At least 3 GB memory
- Windows XP or newer; Linux: every distribution based on Debian/Ubuntu or Arch Linux [See list]()

> [!WARNING]  
> Natively, Windows XP is supported. But we don't officially support such old systems. Also, Windows 10 will be supported by us until October 2027.

### Supported and tested systems
| System | Supported | Tested |
| ------ | --------- | ------ |
| Debian 11-13 | ⚠️ | ⚠️ |
| Ubuntu | ⚠️ | ❌ |
| Arch Linux | ⚠️ | ❌ |
| Cutefish OS | ⚠️ | ❌ |
| Zorin OS | ⚠️ | ❌ |
| Windows XP-8.1 | ⚠️ | ❌ |
| Windows 10 | ✅ | ✅ |
| Windows 11 | ✅ | ⚠️ |
| Windows Server 2012-2020 | ⚠️ | ⚠️ |
| MacOS High Sierra | ⚠️ | ❌ |
| Old MacOS versions | ⚠️ | ❌ |

⚠️ = May work or is too heavy to maintain at this time.

> As Julian Weinelt does not have a Mac, he's not able to test or export it. If you want to help, please open a ticket on Discord!

Any help is welcome! If you test Caesar on a system not listed here or marked as not tested, please open an issue!

## How the client works
In general, the client for Caesar is divided into 2 parts: the Frontend and the *Worker*.
The Frontend will display information on your screen, while the worker handles background processes, notifications, downloads and so on.
Both parts are connected to each other using a *web socket.*

There are some additional parts that are going to be downloaded

## Installing on Windows
First, download the latest [Setup File](https://github.com/JWeinelt/Caesar/releases).

Double-click it to run. Follow the instructions on your screen.

## Installing on Linux
## Installing on MacOS

> [!CAUTION]
> MacOS support is mainly community-driven.