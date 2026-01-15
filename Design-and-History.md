This page discusses g3man's design and history

## Void Stranger Endless Void
Void Stranger Endless Void (EV) is as of now the biggest mod utilizing g3man, but predates it by a lot.
It is the first "proto-g3man" mod, to my knowledge the first ever GameMaker mod to utilize the data merging idea, where the mod has its own GameMaker project whose assets get copied to the base game by reading from its datafile. It used an UndertaleModTool .csx script for the merging, an archaeic custom made patching language, and a series of Bash/Batch scripts for its build system.

## Nubby's Forgery
Nubby's Forgery is another mod I wrote that now uses g3man. When I wanted to write a modloader for Nubby's Number Factory, taking EV's mod structure seemed like a good choice. Forgery could load its own "sub mods", and they run code using the [Catspeak](https://github.com/katsaii/catspeak-lang) scripting language.

Like Endless Void, it used an UndertaleModTool .csx script for the merging, an archaeic custom made patching language, and a series of Bash/Batch scripts for its build system.

Nubby's Forgery is what lead to g3man, or more precisely one of its limitations: Mods could not modify vanilla code.
So, I set out to make a patcher application so mods could make changes to the games code.

## Forgery Manager
This application is the first real iteration of g3man. It was C++, using GTKmm for UI, and had you manually downloading UndertaleModCli so it could execute it with a specific .csx script and patch mods that way.

- Worked only for Nubby's Number Factory, but could have been made game-independent in the future
- Visually, it looks very similar to g3man today

You can still view this application and its code in the `forgery-manager` branch in the g3man repository.

Once I realized the level of interaction Forgery Manager needed from UndertaleModLib, I realized that calling UndertaleModCli was infeasible and really ugly. So I set out to rewrite it in C# so I could use UndertaleModLib directly.

## g3man
I realized while making Forgery Manager that it wouldn't be hard to generalize all this work for all GameMaker games.
So, with the port to C# and Gir.Core, I expanded Forgery Manager's scope, and renamed it to g3man.

New features mainly included:
- Should work for any game
- Mod profiles to switch between sets of mods
- Mod scripting
- gmlp, a saner patching language

## gmlpweb

hexfae, who made the level server for Void Stranger ([Void Voyager](https://github.com/hexfae/voyager/)), created gmlpweb after we realized something like that would be possible. It uses [Blazor](https://dotnet.microsoft.com/en-us/apps/aspnet/web-apps/blazor) in order to compile gmlp's C# core into WebAssembly so it can be run on the browser, and everything is done client-side. It also inadvertently has the Underanalyzer decompiler and compiler built in, fully on the browser, which is fun. 

It also supports a disassembly view, so you can use it like a [Compiler Explorer](https://godbolt.org/) but for GameMaker, if you really want to.

## frida
To replace Endless Void's Bash/Batch build scripts, I rewrote them in Python. This is what frida is now. It took like a fifth of the effort to write, is much cleaner overall, with better errors and more functionality, and I didn't have to do it twice over in each language.

And WOW Bash sucks but FUCK batch especially.

## Inspiration
I was very inspired by the [Fabric](https://fabricmc.net/) modloader for Minecraft, and I hope this can be seen in several ways in the project. On many occasions, if I had some problem that Fabric had to tackle, I would look at its solution first.

## Did I Have Fun
yeah