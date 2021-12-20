Akko is a moderation bot at its core, but it can have its functionalities extended through the usage of mods (which we will refer to as "cogs"). Cogs are loaded at runtime and add extra functionalities either through new commands, methods subscribed to Discord's websocket events, or both. This guide describes the steps necessary to successfully create a cog for Akko.

## Prerequisites
- Intermediate knowledge in the C# programming language.
- Familiarity with [Task-based Asynchronous Pattern][TAP-Guide].
- An IDE for C# (which one boils down to personal preference, but [Visual Studio][VS-Download] or [Rider][Rider-Download] are recommended)
- Git (preferably integrated with your IDE)

## Setup
- Clone this repository and load the solution file.
- Create a **Class Library** project within the solution. Name it however you like. This guide will use `TestCog` as an example.
- Add `AkkoCore` as a project reference.

## Basics - Creating new Commands
- Creating new commands is really easy. Start off by creating a **public** class and inherit `AkkoCommandModule`.
- Now create a **public** method. It **must** contain a `CommandContext` as the first parameter and return a `Task`.
- Add the `Command` attribute to the method.
- Write the body of the method. In this example, the command will simply react with a predefined message.
- The final code should look similar to this.

```cs
using AkkoCore.Commands.Abstractions;
using DSharpPlus.CommandsNext;
using DSharpPlus.CommandsNext.Attributes;
using System.Threading.Tasks;

namespace TestCog
{
    public class TestCommands : AkkoCommandModule
    {
        [Command("test")]
        public async Task MyTestCommandAsync(CommandContext context)
        {
            await context.RespondAsync("This is my awesome cog!");
        }
    }
}
```

- For more information on command creation, check out [DSharpPlus' documentation][Dsp-Commands].

## Compile your Cog
- Publish your cog. This guide will assume a `Portable` publish (framework-dependent, cross-platform build) done through `dotnet publish -c Release`.
- Go to the output folder and look for a `.dll` file with the same name you gave to the cog's project.

![The output folder][Publish-Output]

- Copy this file into the `Cogs` folder of your bot.
- Run the bot and try to use the command you created.

![The command in use][Cog-Command]

## Advanced Topics
### Service Registration
As you begin to write more complex commands, you'll find that you need a way to get data in and out of them. Although you could use static classes to accomplish this, the preferred way of doing it would be through [dependency injection][Dependency-Injection].

Akko uses `Microsoft.Extensions.DependencyInjection` for this, so you don't need to worry about setting up a DI system yourself. Registering your services is really easy, you only need to apply the `CommandServiceAttribute` attribute to your service class.

```cs
[CommandService(ServiceLifetime.Singleton)]
public class MyService { }
```

Then the service can be injected on classes that need it.

```cs
public class SomeClass
{
    private readonly MyService _service;

    public SomeClass(MyService service)
    {
        _service = service
    }

    // Do stuff
}
```

If you want to register your service under a specific interface or parent class, you can define it in the generic parameter.

```cs
[CommandService<IMyService>(ServiceLifetime.Singleton)]
public class MyService : IMyService { }
```

Just make sure your service actually implements/inherits the type in the generic parameter, otherwise you're going to get an error during startup.

If you want to learn more, check out the guidelines [here][DI-Guidelines].

#### Service Lifetime
This is a common concept in dependency injection. The lifetime of a service determines how often your service is going to be instantiated. The available types are:

| Type      | Description                                                            | Requires IServiceScope |
|:----------|:-----------------------------------------------------------------------|:-----------------------|
| Singleton | Is instantiated once and is reused throughout the program's lifetime.  | No                     |
| Scoped    | Is instantiated once for every request and reused within that request. | Yes                    |
| Transient | A new instance is always created, no matter what.                      | Yes                    |

### ICogSetup
Command modules have their dependencies automatically resolved through dependency injection, but sometimes your cogs will require better integration with Akko's inner workings. To address that, Akko exposes the `ICogSetup` interface so cogs can define what needs to be done for them to work. Akko then scans the cogs for classes that implement this interface and perform the actions defined in them.

Create a class and implement the `ICogSetup` interface. The class itself doesn't need to be public, but it **must contain a default public constructor**) Let's go through each of its members.

| Member                     | Description                                                                                                                                                                                                                                                                                                                          |
|:---------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Name                       | Defines the name of the cog. It’s not important for registration.                                                                                                                                                                                                                                                                    |
| Author                     | Defines the author of the cog. It's not important for registration.                                                                                                                                                                                                                                                                  |
| Version                    | Defines the version of this cog. It's not important for registration.                                                                                                                                                                                                                                                                |
| Description                | A brief description of what the cog does.  It's not important for registration.                                                                                                                                                                                                                                                      |
| LocalizationDirectory      | Defines the local path of the directory Akko should look for localization files of the cog, if they exist. This registers the response strings in those files into the `ILocalizer` in the DI container. If the cog doesn't use localization files, leave it as `null` or `string.Empty`.                                            |
| RegisterServices           | Use this method to add your own services to the DI container, specifically those that require a factory method or a concrete implementation of it. If the service doesn't require either of these, apply the `CommandServiceAttribute` attribute to it instead. If the cog doesn't have services of its own, leave the method empty. |
| RegisterSlashCommands      | Use this method to add slash commands to Akko or subscribe your own methods related to interactivity to Discord's websocket events. If the cog doesn't have either, leave the method empty.                                                                                                                                          |
| RegisterArgumentConverters | Use this method to add argument converters to the command handler. Argument converters enable custom types to be used directly from command methods. Refer to [DSharpPlus' documentation][Dsp-Arguments] for more information. If the cog doesn't have any argument converter, leave the method empty.                               |

### Nuget Dependencies
If your cog depends on a Nuget package that Akko does not use, you'll have to include the `.dll` for that package in the same folder as the `.dll` of your cog.

[TAP-Guide]: https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/async/
[VS-Download]: https://visualstudio.microsoft.com/
[Rider-Download]: https://www.jetbrains.com/rider/
[Publish-Output]: https://i.imgur.com/lOsv5AQ.png
[Cog-Command]: https://i.imgur.com/dHbAvmM.png
[Dsp-Commands]: https://dsharpplus.github.io/articles/commands/intro.html#taking-user-input
[Dsp-Arguments]: https://dsharpplus.github.io/articles/commands/argument_converters.html
[Dsp-Components]: https://dsharpplus.github.io/articles/advanced_topics/buttons.html
[Dependency-Injection]: https://docs.microsoft.com/en-us/dotnet/core/extensions/dependency-injection
[DI-Guidelines]: https://docs.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines