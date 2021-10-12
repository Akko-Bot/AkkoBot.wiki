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
### ICogSetup
Command modules have their dependencies automatically resolved through dependency injection, but sometimes your cogs will require better integration with Akko's inner workings, whether because they need to define and resolve services on their own or because they need to register things at startup. To address that, Akko exposes the `ICogSetup` interface so cogs can define what needs to be done for them to work. Akko then scans the cogs for classes that implement this interface and perform the actions defined in them.

- Create a class and implement `ICogSetup`. The class itself doesn't need to be public, but it **must contain a default public constructor**) Let's go through each of its members.
	- **Name**: defines the name of the cog. It's not important for registration.
	- **Author**: defines the author of the cog. It's not important for registration.
	- **LocalizationDirectory**: defines the local path of the directory Akko should look for localization files of the cog, if they exist. This registers the response strings in those files into the `ILocalizer` in the DI container. If the cog doesn't use localization files, leave it as `null` or `string.Empty`.
	- **RegisterServices**: use this method to add your own services to the DI container. If the cog doesn't have services of its own, leave the method empty.
	- **RegisterSlashCommands**: use this method to add slash commands to Akko or subscribe your own methods to Discord's websocket events related to interactivity. If the cog doesn't have slash commands, leave the method empty.
	- **RegisterArgumentConverters**: use this method to add argument converters to the command handler. Argument converters enable custom types to be used directly from command methods. Refer to [DSharpPlus' documentation][Dsp-Arguments] for more information. If the cog doesn't have any argument converter, leave the method empty.
	- **RegisterCallbacks**: use this method to subscribe your own methods to Discord's websocket events. If the cog doesn't use events, leave the method empty.
	- **RegisterComponentResponses**: use this method to register controllers for slash commands. Akko's default interaction handler only responds to components whose ID are suffixed with `_update` or `_end`. Refer to [DSharpPlus' documentation][Dsp-Components] for more information on how message components work. If the cog doesn't need controllers for interactive messages, leave the method empty.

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