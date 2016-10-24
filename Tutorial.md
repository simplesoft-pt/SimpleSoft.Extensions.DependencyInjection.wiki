## Content
* [Why should I use this library?](/gravity00/SimpleSoft.Extensions.DependencyInjection/wiki/Tutorial#why-should-i-use-this-library)
* [Installation](/gravity00/SimpleSoft.Extensions.DependencyInjection/wiki/Tutorial#installation)
* [Service attributes](/gravity00/SimpleSoft.Extensions.DependencyInjection/wiki/Tutorial#service-attributes)

## Why should I use this library?
Here are some of the reasons to use this little library:

1. **Scanning assemblies for services** - if your dependency injection requirements aren't too complex, allowing the usage of `IServiceCollection` facade interface, and creating methods like `AddMvc` for you business logic is out of question because you use CI and use a plugin system to load your services, you can use `ServiceAttribute` or `IServiceConfigurator` classes to scan your assemblies and load them into the service collection;
2. **`IServiceConfigurator` to aggregate related registrations** - if you wan't to put all related service registrations into a single bag, you can create `IServiceConfigurator` implementations and scan of manually add them into the services collection;

## Installation
SimpleSoft's DependencyInjection can be installed via [NuGet](https://www.nuget.org/packages/SimpleSoft.Extensions.DependencyInjection) packages. Just run the following command in your project or search for it in Visual Studio NuGet package explorer:

```Powershell
Install-Package SimpleSoft.Extensions.DependencyInjection
```
## Service attributes
This library brings the `ServiceAttribute` that can be used to mark some class to be loaded as a service into the `IServiceCollection`. The following code represents an interface that will be used to log messages, and an implementation that outputs those messages into the command line:
```csharp
public interface ILogger
{
	void Log(string message);
}

public class Logger : ILogger, IDisposable
{
	public void Log(string message)
	{
		Console.WriteLine(message);
	}

	public void Dispose()
	{
		//  do nothing
	}
}
```
Lets list some service registration examples using the `ServiceAttribute`:
*  _Singleton service, only resolvable by its interfaces_
```csharp
[Service]
public class Logger : ILogger, IDisposable
{
    \\ ...
}
```
```csharp
\\ equivalent code
serviceCollection.AddSingleton<ILogger, Logger>();
serviceCollection.AddSingleton<IDisposable, Logger>();
```
*  _Transient service, only resolvable by specific interfaces_
```csharp
[Service(ServiceLifetime.Transient, TypesToRegister = new[] {typeof(ILogger)})]
public class Logger : ILogger, IDisposable
{
    \\ ...
}
```
```csharp
\\ equivalent code
serviceCollection.AddTransient<ILogger, Logger>();
```
*  _Scoped service, using `TryAdd` and resolvable by its interfaces and implementation_
```csharp
[Service(ServiceLifetime.Scoped, TryAdd = true, Registration = RegistrationType.All)]
public class Logger : ILogger, IDisposable
{
    \\ ...
}
```
```csharp
\\ equivalent code
serviceCollection.TryAddScoped<ILogger, Logger>();
serviceCollection.TryAddScoped<IDisposable, Logger>();
serviceCollection.TryAddScoped<Logger>();
```