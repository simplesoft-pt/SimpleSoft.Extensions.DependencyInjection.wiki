## Content
* [Why should I use this library?](/gravity00/SimpleSoft.DependencyInjection/wiki/Tutorialhttps://github.com/gravity00/SimpleSoft.DependencyInjection/wiki/_new#why-should-i-use-this-library)
* [Installation](/gravity00/SimpleSOAPClient/wiki/Tutorial#installation)

## Why should I use this library?
Here are some of the reasons to use this little library:

1. **Scanning assemblies for services** - if your dependency injection requirements aren't too complex, allowing the usage of `IServiceCollection` facade interface, and creating methods like 'AddMvc' for you business logic is out of question because you use CI and use a plugin system to load your services, you can use `ServiceAttribute` or `IServiceConfigurator` classes to scan your assemblies and load them into the service collection;
2. **`IServiceConfigurator` to aggregate related registrations** - if you wan't to put all related service registrations into a single bag, you can create `IServiceConfigurator` implementations and scan of manually add them into the services collection;

## Installation
SimpleSoft's DependencyInjection can be installed via [NuGet](https://www.nuget.org/packages/SimpleSoft.DependencyInjection) packages. Just run the following command in your project or search for it in Visual Studio NuGet package explorer:

```Powershell
Install-Package SimpleSoft.DependencyInjection
```
