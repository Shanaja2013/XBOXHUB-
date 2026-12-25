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
<?xml version="1.0" encoding="utf-8"?>
<Package
  xmlns="http://microsoft.com"
  xmlns:mp="http://microsoft.com"
  xmlns:uap="http://microsoft.com"
  xmlns:rescap="http://microsoft.com"
  IgnorableNamespaces="uap mp rescap">

  <Identity Name="Shanaja2013.XboxHub" Publisher="CN=Shanaja2013" Version="1.0.0.0" />

  <Properties>
    <DisplayName>XboxHub</DisplayName>
    <PublisherDisplayName>Shanaja2013</PublisherDisplayName>
    <Logo>Assets\StoreLogo.png</Logo>
  </Properties>

  <Dependencies>
    <TargetDeviceFamily Name="Windows.Xbox" MinVersion="10.0.19041.0" MaxVersionTested="10.0.22621.0" />
    <TargetDeviceFamily Name="Windows.Desktop" MinVersion="10.0.19041.0" MaxVersionTested="10.0.22621.0" />
  </Dependencies>

  <Resources>
    <Resource Language="de-de" />
  </Resources>

  <Applications>
    <Application Id="App" Executable="$targetnametoken$.exe" EntryPoint="XboxHub.App">
      <uap:VisualElements
        DisplayName="XboxHub"
        Square150x150Logo="Assets\Square150x150Logo.png"
        Square44x44Logo="Assets\Square44x44Logo.png"
        Description="Emulator Launcher und USB Dateimanager für Xbox Series"
        BackgroundColor="#107C10">
      </uap:VisualElements>
    </Application>
  </Applications>

  <Capabilities>
    <Capability Name="internetClient" />
    <uap:Capability Name="removableStorage" />
    <rescap:Capability Name="broadFileSystemAccess" />
  </Capabilities>
</Package>
