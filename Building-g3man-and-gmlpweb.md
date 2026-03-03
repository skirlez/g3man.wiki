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
3. Run `pacman -Syu && pacman -S mingw-w64-x86_64-libadwaita` to install libadwaita (and GTK4)
4. Download .NET 10 SDK
5. Clone the repository
6. Run `dotnet build g3man` inside the repository folder
   If you changed your MSYS2 installation folder from the default of `C:\msys64`, provide the path to it using the `/p:MinGWFolder=(MSYS2 installation path)\mingw64"` parameter.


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
