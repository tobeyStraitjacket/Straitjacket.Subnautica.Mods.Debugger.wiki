# Straitjacket Subnautica Debugger Wiki
**This wiki will assume you are already familiar with C#, setting up a class library project and the basics of Subnautica modding via QModManager and Harmony.**

In other words, I won't be giving you a tutorial on how to mod Subnautica here. You should already be capable of building a mod before you attempt to work this utility.

## Getting Started
The `StraitJacket.Harmony.Debugger` class is the main API between your code and the Debugger.

To use it in your projects, you'll need to include a reference to the `Straitjacket.Harmony.dll` found in `Subnautica\QMods\Straitjacket Subnautica Debugger` in your project, and include a `using Straitjacket.Harmony` statement at the top of any classes which will be referencing the Debugger.

The XML documentation file `Straitjacket.Harmony.xml` will provide your IDE with documentation tooltips for interfacing with the core of the Debugger utility.

Additionally, you will need to compile targeting the .NET Framework 4.5, rather than the standard .NET Framework 4. This shouldn't affect your mods negatively in any way, but to be on the safe side, we advise that once you have finished work on your mod and you no longer need the Debugger, you should remove it and the reference to it from your project, and switch back to .NET Framework 4 for your release build.