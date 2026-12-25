# XboxHub/
├── .github/
│   └── workflows/
│       └── build-xbox.yml
├── XboxHub/
│   ├── XboxHub.csproj
│   ├── Package.appxmanifest
│   ├── App.xaml
│   ├── App.xaml.cs
│   ├── MainPage.xaml
│   └── MainPage.xaml.cs
└── XboxHub.sln
name: Build XboxHub UWP

on:
  push:
    branches: [ "main" ]
  workflow_dispatch:

jobs:
  build:
    runs-on: windows-latest

    steps:
    - name: Repository auschecken
      uses: actions/checkout@v4

    - name: MSBuild einrichten
      uses: microsoft/setup-msbuild@v2

    - name: NuGet Pakete wiederherstellen
      run: msbuild XboxHub.sln /t:Restore /p:Configuration=Release /p:Platform=x64

    - name: Xbox UWP Paket (.msix) bauen
      run: >
        msbuild XboxHub/XboxHub.csproj
        /p:Configuration=Release
        /p:Platform=x64
        /p:UapAppxPackageBuildMode=SideloadOnly
        /p:AppxBundle=Never
        /p:GenerateAppxPackageOnBuild=true
        /p:AppxPackageSigningEnabled=false

    - name: Fertiges Xbox-Paket hochladen
      uses: actions/upload-artifact@v4
      with:
        name: XboxHub-Series-Package
        path: XboxHub/AppPackages/**/*.msix
