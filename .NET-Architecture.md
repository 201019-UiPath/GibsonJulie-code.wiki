# Revature Training Notes

## .Net Architecture

### **Implementations**
> 1. .NET framework
> 2. .NET Core
> 3. Mono
> 4. Universal Windows Platform
> - a .NET **app** runs in one or more implementations of .NET
> - **.NET Standard** - API specification common to all implementations of .NET

### .NET Standard Facts
>- Versions are **additive** incorporating all APIs from previous versions
> > - higher versions mean more APIs available, 
> > - lower versions means more platforms it's compatible with
>
> - Versions are **immutable** and frozen in the final state
> - .NET Standard reference assemblies are **distributed** with **NuGet** 

### **.NETStandard.Library** metapackage 
> - references complete set of NuGet packages that define .NET Standard
> - describes/provides access to ~40 .NET packages and associated APIs 

### .Net Framework
> - Original implementation
> - **Optimized for Windows desktop apps**

### .NET Core
> - Cross platform
> > - MacOS, Windows, Linux
> - Designed to handle server and cloud workloads at scale
> - Implements .NET Standard
> > - Can run on .NET core, ASP.NET, Windows Forms, Windows Presentation foundation
>

### Universal Windows Platform (UWP)
> - Used for **touch** enabled windows apps and **IOT**
> - Designed to Unify devices
> > - PCs, Tablets, phones, XBOX
> - UWP Provides
>>- centralized app store
>>- App Container
>>- Can be written in: **c#, VB, Javascript**
>>> - _C# and VB use .NET core APIs_
>

### .NET Runtimes
> - **Runtime** is the execution environment for a **managed** program
> > - **_eg_**. OS is part of runtime environment but not .NET runtime
>
> - .NET Runtimes Examples
> > - Common Language Runtime (CLR) for .NET Framwork
> > - Core Common Language Runtime for .NET core
>

### ASP.NET Core
> - Cross Platform
> - high performance
> - open source framework
> - Used for building cloud based **internet-connected** applications
> - **Used for**: 
> > - **Web Apps**, **IoT**, **mobile Backends**
> > - Deploy local or cloud
> > - Run on .NET core or .NET framework
> - **Benefits**
> > - Integrated testing, webUI, webAPIs
> > - Develop with Windows, MacOS, Linux
> > - Support for hosting **Remote Procedure Call** services
> > > - [RPC Link](https://searchapparchitecture.techtarget.com/definition/Remote-Procedure-Call-RPC#:~:text=Remote%20Procedure%20Call%20(RPC)%20is,systems%20like%20a%20local%20system.)
> > - Cloud ready environment based configuration system
> > - Built in **dependancy Injection**
>>- Lightweight modular HTTP request pipeline
>>- Host on Docker, IIS, Kestrel, etc
>>- Integration with client-side frameworks and lib 
>>>- Angular, Bootstrap









 




 





