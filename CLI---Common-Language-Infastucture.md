# CLI Common Language Infrastructure
## CLI
> - enables an application program written in any programming language to be run on any OS using a **common runtime program** rather than a language-specific one. 
> - provides virtual execution environment
> - **[CLI](https://docs.microsoft.com/en-us/dotnet/standard/managed-execution-process)**

## CTS Common Type System
>- **CTS** is used by the CLR to enforce **strict typing** and **code verification**
>- Managed code conforms to CTS by:
>>- describes all data types and all related constructs supported by CLR
>>- details how data can be represented in the .NET metadata format
>>- specifies how entities can interact with each other

## CTS data types
>- CTS provides library of the basic primitive data types 
>- **two** main types
>>- value and reference 
>- **catagories of types**
>>- classes, structs, enums, interfaces, delegates
>- **CTS** defines all other properties of types
>>- Access modifiers, valid type members, inheritance, overloading

## Common Language Specification 
>- Specified commonalities required to enable full interoperability
>>- is a subset of CTS
>>>- all rules applied to CLS apply to CTS
>>- CLS defines set of rules for languages to follow 

## Common Intermediate Language (CIL)
>- intermediate language binary instruction set defined within Common Language Infastructure (CLI)
>- CIL instruction executed by CLR 
>- languages that target CLI compile to CIL
>- runtimes **Just-in-Time** compile CIL instructions to **native code**

## Just in Time (JIT) compiler
>- compilation at **runtime**
>- assumes some code might never be executed
>- CIL converted as needed during **execution**
>- stores the resulting native code in memory so that its accessible 

## Virtual Execution System
>- Runtime system of CLI 
>- CLR is .NET frameworks implementation of VES 




