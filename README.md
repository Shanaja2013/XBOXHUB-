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
<Page
    x:Class="XboxHub.MainPage"
    xmlns="http://microsoft.com"
    xmlns:x="http://microsoft.com"
    Background="#121212"
    RequestedTheme="Dark">

    <Grid Padding="40">
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="*"/>
            <RowDefinition Height="Auto"/>
        </Grid.RowDefinitions>

        <!-- Header -->
        <StackPanel Orientation="Horizontal" Spacing="20" Margin="0,0,0,25">
            <TextBlock Text="XboxHub" FontSize="36" FontWeight="Bold" Foreground="#107C10"/>
            <TextBlock Text="Emulatoren • USB ISO-Manager • Updates" FontSize="18" VerticalAlignment="Center" Foreground="#AAAAAA"/>
        </StackPanel>

        <!-- Hauptbereich -->
        <Pivot Grid.Row="1">
            <!-- Tab 1: Emulatoren -->
            <PivotItem Header="Emulatoren">
                <StackPanel Orientation="Horizontal" Spacing="25" Margin="0,20,0,0">
                    <Button Width="260" Height="160" Click="LaunchDolphin_Click" Background="#1E1E1E">
                        <StackPanel>
                            <TextBlock Text="Dolphin" FontSize="24" FontWeight="Bold"/>
                            <TextBlock Text="GameCube &amp; Wii" Foreground="#AAAAAA" Margin="0,5,0,0"/>
                        </StackPanel>
                    </Button>

                    <Button Width="260" Height="160" Click="LaunchNXBox_Click" Background="#1E1E1E">
                        <StackPanel>
                            <TextBlock Text="NXBox" FontSize="24" FontWeight="Bold"/>
                            <TextBlock Text="Nintendo Switch" Foreground="#AAAAAA" Margin="0,5,0,0"/>
                        </StackPanel>
                    </Button>
                </StackPanel>
            </PivotItem>

            <!-- Tab 2: USB & Dateimanager -->
            <PivotItem Header="USB &amp; ISO-Manager">
                <Grid Margin="0,20,0,0">
                    <Grid.RowDefinitions>
                        <RowDefinition Height="Auto"/>
                        <RowDefinition Height="*"/>
                    </Grid.RowDefinitions>

                    <StackPanel Orientation="Horizontal" Spacing="15" Margin="0,0,0,15">
                        <Button Content="USB-Laufwerke scannen" Click="ScanUsb_Click" Background="#107C10"/>
                        <Button Content="ISO / ROM Datei auswählen" Click="PickRomFile_Click"/>
                        <Button Content="Ausgewählte Datei in Spiele-Ordner kopieren" Click="CopyToLocal_Click"/>
                    </StackPanel>

                    <ListView x:Name="FileListView" Grid.Row="1" Background="#1A1A1A" Padding="10">
                        <ListView.ItemTemplate>
                            <DataTemplate>
                                <StackPanel Orientation="Horizontal" Spacing="15" Padding="5">
                                    <TextBlock Text="{Binding Name}" FontSize="18" FontWeight="SemiBold"/>
                                    <TextBlock Text="{Binding Path}" FontSize="14" Foreground="#888888" VerticalAlignment="Center"/>
                                </StackPanel>
                            </DataTemplate>
                        </ListView.ItemTemplate>
                    </ListView>
                </Grid>
            </PivotItem>

            <!-- Tab 3: Updates -->
            <PivotItem Header="Updates &amp; Device Portal">
                <StackPanel Spacing="15" Margin="0,20,0,0" MaxWidth="600" HorizontalAlignment="Left">
                    <TextBlock Text="App- &amp; Emulator-Updates verwalten" FontSize="22" FontWeight="Bold"/>
                    <TextBlock Text="Auf der Xbox werden Updates (neue .msix / .appx Pakete) vom USB-Stick über das lokale Xbox Device Portal installiert." TextWrapping="Wrap" Foreground="#CCCCCC"/>
                    <Button Content="Update-Paket (.msix) auf USB suchen" Click="CheckUsbUpdate_Click" Background="#107C10"/>
                    <Button Content="Xbox Device Portal öffnen (Updates installieren)" Click="OpenDevicePortal_Click"/>
                </StackPanel>
            </PivotItem>
        </Pivot>

        <!-- Statusleiste -->
        <TextBlock x:Name="StatusText" Grid.Row="2" Text="Bereit." Foreground="#107C10" FontSize="16" Margin="0,15,0,0"/>
    </Grid>
</Page>
