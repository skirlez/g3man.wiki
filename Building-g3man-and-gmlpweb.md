## Building g3man

### Nix/NixOS
The included flake has package and devshell outputs, i.e. you can:
```bash
nix develop
dotnet build g3man
```
or:
```bash
nix build
```

### Linux (Other)

1. Install GTK4 and libadwaita
2. Download .NET 10 SDK
3. Clone the repository
4. Run `dotnet build g3man` inside the repository folder

### Windows

1. Download and install [msys2](https://www.msys2.org/). 
2. Open the MSYS2 MINGW64 shell
3. Run `pacman -Syu && pacman -S mingw-w64-x86_64-libadwaita, mingw-w64-x86_64-cmake` to install the necessary libraries.
4. Add paths to PATH (The environment variable): <br>
   Add `C:/msys64/mingw64/bin`. This is how g3man can find GTK and its dependencies. <br>
   Add `C:/msys64/usr/bin` for bash and cmake. <br>
   If you changed the msys64 install location (from C:/msys64 to something else), of course you would need to add that path instead.

5. Download the .NET 10 SDK
6. Clone the repository
7. Run `dotnet build g3man` inside the repository folder from the MINGW64 shell.
   If you don't have access to `dotnet`, you may have to provide the full path to the `dotnet` executable.

You can also use the publishing script, which does not require adding `C:/msys64/mingw64/bin` to PATH, and instead copies all of the libraries to the executable folder.

Do steps 1-3 as before. Then:

4. Install Python (version at least >=3.10)
5. Download the .NET 10 SDK
6. Clone the repository
7. Run `publish.py` inside `g3man/Publishing`
   If you changed your MSYS2 installation folder from the default of `C:\msys64`, provide the path to it using the 
   `MINGWROOT=(MSYS2 installation path)\mingw64"` environment variable.


## Building gmlpweb

### Nix/NixOS
Run:
```bash
nix develop
dotnet build gmlpweb
```

### Anything Else
1. Download .NET 10 SDK
2. Clone the repository
3. `dotnet build gmlpweb`
