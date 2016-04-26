1. Ability to detect installation type based on binary footprint
  - InnoSetup x86/x64
  - NSIS x86/x64
  - MSI x86/x64
2. Basic wizard like UI
  - Installation media selection step
  - Settings step (to show settings installer type should be detected first)
    - Package name (some default like exe name or something from resources should be provided)
    - Version
    - URL list to download in case if package will contain only silent script
    - File list to package files in case of self-contained package
    - Package type (wrap installer or download from web)
    - Publish package sources/do not publish package sources (depending on this setting package sources like powershell scripts, nuspec file will be published to results folder)
    - Publish location (location were package will be published as nuget or nuget + sources or sources only)
3. Finish step (used only to notify user in case of success or exceptions)
4. Basic MSI installer
