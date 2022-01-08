### How to build

#### IDE

Use VS2022 or Rider to clone `https://github.com/Eroge-Helper/ErogeHelper` down.

Fill the command parameters in ErogeHelper's properties like `"D:\Ra-se-n\C' - can't live without you\c.exe" /le` and press F5 to run.

one is full path of game, '/le' or '-le' to start with Locate Emulator

`Ctrl+Shift+B` to compile all things, then check other parts.

#### dotnet6 CLI

```
git clone https://github.com/ErogeHelper/ErogeHelper/
cd /ErogeHelper/ErogeHelper
```

Try `dotnet run "path_to_the_game_executable"`

You may use `-le` option to start by LocateEnumator.

### Publish

- x86_64 

```
dotnet publish -c Release -r win-x64 -o ./bin/Publish/win-x64 --no-self-contained
dotnet publish .\Installer\Installer.csproj -c Release -r win-x64 --self-contained -o ./bin/Publish -p:IsPublishable=true
dotnet publish .\ProcessSelector\ProcessSelector.csproj -c Release -r win-x64 --self-contained -o ./bin/Publish -p:IsPublishable=true
rm .\bin\Publish\*.json
msbuild .\ErogeHelper.ProcessSelector.WinUI\ErogeHelper.ProcessSelector.WinUI.csproj /t:Publish /p:Configuration=Release /p:RuntimeIdentifier=win10-x64 /p:Platform=x64 /p:SelfContained=false /p:PublishDir=../bin/Publish/win-x64 /p:IsPublishable=true
ls * -include *.pdb -recurse | rm
```

- x86_32 

```
dotnet publish -c Release -r win-x86 -o ./bin/Publish/win-x86 --no-self-contained
```

Open `x86 Native Tools Command Prompt for VS 20XX` (This is for loading Unidic in x86 process)

```cmd
cd path_to\ErogeHelper\bin\Publish\win-x86
editbin /largeaddressaware ErogeHelper.exe
```

- Arm64 

```
dotnet publish -c Release -r win-arm64 -o ./bin/Publish/win-arm64 --no-self-contained
rm .\bin\Publish\win-arm64\ErogeHelper.ShellMenuHandler.dll
rm .\bin\Publish\win-arm64\ErogeHelper.ShellMenuHandler.pdb
dotnet publish .\ErogeHelper.ShellMenuHandler\ErogeHelper.ShellMenuHandler.csproj -c Release -r win-x64 -o ./bin/Publish/win-arm64 --self-contained
```
