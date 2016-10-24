## Content
* [How can I use this library?](/gravity00/SimpleSoft.Extensions.DependencyInjection/wiki/Tutorial#how-can-i-use-this-library)
* [Installation](/gravity00/SimpleSoft.Extensions.DependencyInjection/wiki/Tutorial#installation)
* [Service attributes](/gravity00/SimpleSoft.Extensions.DependencyInjection/wiki/Tutorial#service-attributes)
* [Service configurator](/gravity00/SimpleSoft.Extensions.DependencyInjection/wiki/Tutorial#service-configurator)
* [Scanning assemblies](/gravity00/SimpleSoft.Extensions.DependencyInjection/wiki/Tutorial#scanning-assemblies)

## How can I use this library?
Here are some of the ways you can use this little library:

1. **Scanning assemblies for services** - if your dependency injection requirements aren't too complex, allowing the usage of `IServiceCollection` facade interface, and creating methods like `AddMvc` for you business logic is out of question because you use CI and use a plugin system to load your services, you can use `ServiceAttribute` or `IServiceConfigurator` classes to scan your assemblies and load them into the service collection;
2. **`IServiceConfigurator` to aggregate related registrations** - if you wan't to put all related service registrations into a single bag, you can create `IServiceConfigurator` implementations and scan or manually add them into the services collection;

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
## Service configurator
This library brings the `IServiceConfigurator` interface that can be used to manually add services into the  `IServiceCollection`, giving total registration control, but still allowing for assembly scan. The following code represents an interface that will be used to log messages, and an implementation that outputs those messages into the command line, based on a global logging options:
```csharp
public interface ILogger
{
	void Log(string message);
}

public class Logger : ILogger, IDisposable
{
	private readonly LoggerOptions _options;

	public Logger(LoggerOptions options)
	{
		_options = options;
	}

	public void Log(string message)
	{
		if (_options.Enabled)
			Console.WriteLine(message);
	}

	public void Dispose()
	{
		//  do nothing
	}
}

public class LoggerOptions
{
	public bool Enabled { get; set; }
}
```
In this case, because we want to add all the implementations as services, but change the `LoggerOptions.Enabled` to `true`, an implementation of `IServiceConfigurator` will be created.
```csharp
public class LoggerConfigurator : IServiceConfigurator
{
	public void Configure(IServiceCollection services)
	{
		services
			.AddSingleton<ILogger, Logger>()
			.AddSingleton(k => new LoggerOptions
			{
				Enabled = true
			});
	}
}
```
## Scanning assemblies
To help scanning assemblies for classes marked with the `ServiceAttribute` or implementing `IServiceConfigurator` interface, the library offers some extension methods for that. Because you can use both the attributes and configurators, the following code uses all the available options:
```csharp
public interface ILogger
{
	void Log(string message);
}

[Service(TypesToRegister = new[] {typeof(ILogger)})]
public class Logger : ILogger, IDisposable
{
	private readonly LoggerOptions _options;

	public Logger(LoggerOptions options)
	{
		_options = options;
	}

	public void Log(string message)
	{
		if (_options.Enabled)
			Console.WriteLine(message);
	}

	public void Dispose()
	{
		//  do nothing
	}
}

public class LoggerOptions
{
	public bool Enabled { get; set; }
}

public class LoggerConfigurator : IServiceConfigurator
{
	public void Configure(IServiceCollection services)
	{
		services.AddSingleton(k => new LoggerOptions
		{
			Enabled = true
		});
	}
}
```
To scan the assembly and register everything into the `IServiceCollection`, one could use the following code:
```csharp
var provider =
	new ServiceCollection()
		.AddServicesFrom(typeof(Logger).GetTypeInfo().Assembly)
		.BuildServiceProvider();
```