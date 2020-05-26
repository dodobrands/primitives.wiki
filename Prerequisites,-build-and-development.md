# Prerequisites
* [.NET Core SDK](https://dotnet.microsoft.com/download/dotnet-core) version that specified in [global.json](https://github.com/dodopizza/primitives/blob/master/global.json) under **"sdk:version"**

# Building from CLI
```bash
git clone git@github.com:dodopizza/primitives.git
cd ./primitives/src
dotnet build
```
# Building from IDE
1. Clone repository `git clone git@github.com:dodopizza/primitives.git`
2. Open **./src/Dodo.Primitives.sln** with [Microsoft Visual Studio 2019 or higher](https://visualstudio.microsoft.com/downloads) or [Jetbrains Rider 2020 or higher](https://www.jetbrains.com/rider/)
3. Rebuild Solution (Right click on solution in solution explorer - Rebuild Solution)

# Development
1. [Build project from IDE](#building-from-ide) with instructions above
2. Unload **Dodo.Primitives.IL** (Right click - Unload project)
3. Done)