Installers have next things:

1. Resources.
2. Some installers can be extracted with 7z (for example burn contains lots of XML which could help to detect product)
3. Product info can be extracted from Version Info resources.

.Net Core has ported VersionInfo: https://dotnet.myget.org/feed/dotnet-core/package/nuget/System.Diagnostics.FileVersionInfo

InnoSetup resource example:
```
1 VERSIONINFO
FILEVERSION 2,1,0,6
PRODUCTVERSION 2,1,0,6
FILEOS 0x4
FILETYPE 0x1
{
BLOCK "StringFileInfo"
{
	BLOCK "000004b0"
	{
		VALUE "Comments", "This installation was built with Inno Setup."
		VALUE "CompanyName", "GOG.com                                                     "
		VALUE "FileDescription", "Grim Dawn Setup                                             "
		VALUE "FileVersion", "2.1.0.6             "
		VALUE "LegalCopyright", "© 2015 GOG Ltd. All rights reserved.                                                                "
		VALUE "ProductName", "Grim Dawn                                                   "
		VALUE "ProductVersion", "2.1.0.6                                           "
	}
}

BLOCK "VarFileInfo"
{
	VALUE "Translation", 0x0000 0x04B0
}
}
```

Burn itself is MSZip archive. When we extract it and scan contents we may find "BootstrapperApplication".

Burn manifest example:
```xml
<?xml version="1.0" encoding="utf-16"?>
<BootstrapperApplicationData xmlns="http://schemas.microsoft.com/wix/2010/BootstrapperApplicationData">
  <WixBundleProperties DisplayName="Microsoft .NET Core CLI for Windows (1.0.0-rc2-002476)" LogPathVariable="WixBundleLog" Compressed="yes" Id="{8dcdc3f1-47c6-473c-b94f-8d3aa58a7ba7}" UpgradeCode="{469A9D7B-5F4E-7453-2602-3410C57107A5}" PerMachine="yes" />
  <WixPackageProperties Package="VC_redist.x64.exe" Vital="yes" DisplayName="Microsoft Visual C++ 2015 Redistributable (x64) - 14.0.23506" Description="Microsoft Visual C++ 2015 Redistributable (x64) - 14.0.23506" DownloadSize="14773216" PackageSize="14773216" InstalledSize="14773216" PackageType="Exe" Permanent="yes" LogPathVariable="WixBundleLog_VC_redist.x64.exe" RollbackLogPathVariable="WixBundleRollbackLog_VC_redist.x64.exe" Compressed="no" DisplayInternalUI="no" Version="14.0.23506.0" Cache="yes" />
  <WixPackageProperties Package="dotnet_dev_win_x64.1.0.0_rc2_002476.msi" Vital="yes" DisplayName="Microsoft .NET Core CLI for Windows (1.0.0-rc2-002476)" DownloadSize="7598608" PackageSize="7598608" InstalledSize="19121601" PackageType="Msi" Permanent="no" LogPathVariable="WixBundleLog_dotnet_dev_win_x64.1.0.0_rc2_002476.msi" RollbackLogPathVariable="WixBundleRollbackLog_dotnet_dev_win_x64.1.0.0_rc2_002476.msi" Compressed="yes" DisplayInternalUI="no" ProductCode="{DD2E8181-E9DC-4967-A353-5BC0DD148DC6}" UpgradeCode="{BB82B0BA-558F-5291-3DFA-5D51F91124B1}" Version="4.0.2476" Cache="yes" />
  <WixPackageProperties Package="dotnet_sharedframework_win_x64.1.0.0_rc2_3002476.msi" Vital="yes" DisplayName="Microsoft .NET Core (Microsoft.NETCore.App 1.0.0-rc2-3002476)" DownloadSize="20684800" PackageSize="20684800" InstalledSize="60260383" PackageType="Msi" Permanent="no" LogPathVariable="WixBundleLog_dotnet_sharedframework_win_x64.1.0.0_rc2_3002476.msi" RollbackLogPathVariable="WixBundleRollbackLog_dotnet_sharedframework_win_x64.1.0.0_rc2_3002476.msi" Compressed="yes" DisplayInternalUI="no" ProductCode="{EB3BD29A-26ED-47D9-814F-62344D3CF6E3}" UpgradeCode="{1BB337C2-5BD3-6B73-76BF-4F0ABABFD459}" Version="1.0.0" Cache="yes" />
  <WixPackageProperties Package="dotnet_host_win_x64.1.0.0_rc2_002476.msi" Vital="yes" DisplayName="Microsoft .NET Core Host for Windows (1.0.0-rc2-002476)" DownloadSize="897024" PackageSize="897024" InstalledSize="1167344" PackageType="Msi" Permanent="no" LogPathVariable="WixBundleLog_dotnet_host_win_x64.1.0.0_rc2_002476.msi" RollbackLogPathVariable="WixBundleRollbackLog_dotnet_host_win_x64.1.0.0_rc2_002476.msi" Compressed="yes" DisplayInternalUI="no" ProductCode="{3CF5D70A-28E9-404D-9A0E-C0DE9FEF418B}" UpgradeCode="{4553594B-D821-40E0-9A54-9697B13E344C}" Version="4.0.2476" Cache="yes" />
  <WixPayloadProperties Payload="VC_redist.x64.exe" Package="VC_redist.x64.exe" Name="VC_redist.x64.exe" Size="14773216" DownloadUrl="http://go.microsoft.com/fwlink/?LinkID=615460&amp;amp;clcid=0x409" LayoutOnly="no" />
  <WixPayloadProperties Payload="dotnet_dev_win_x64.1.0.0_rc2_002476.msi" Package="dotnet_dev_win_x64.1.0.0_rc2_002476.msi" Container="WixAttachedContainer" Name="dotnet-dev-win-x64.1.0.0-rc2-002476.msi" Size="618496" LayoutOnly="no" />
  <WixPayloadProperties Payload="cabF479551E3C14FC369E53B44D4023C900" Package="dotnet_dev_win_x64.1.0.0_rc2_002476.msi" Container="WixAttachedContainer" Name="dnet-1.cab" Size="6980112" LayoutOnly="no" />
  <WixPayloadProperties Payload="dotnet_sharedframework_win_x64.1.0.0_rc2_3002476.msi" Package="dotnet_sharedframework_win_x64.1.0.0_rc2_3002476.msi" Container="WixAttachedContainer" Name="dotnet-sharedframework-win-x64.1.0.0-rc2-3002476.msi" Size="20684800" LayoutOnly="no" />
  <WixPayloadProperties Payload="dotnet_host_win_x64.1.0.0_rc2_002476.msi" Package="dotnet_host_win_x64.1.0.0_rc2_002476.msi" Container="WixAttachedContainer" Name="dotnet-host-win-x64.1.0.0-rc2-002476.msi" Size="897024" LayoutOnly="no" />
  <WixStdbaInformation LicenseFile="eula.rtf" />
  <WixStdbaOptions ShowVersion="1" ShowFilesInUse="1" />
  <WixStdbaOverridableVariable Name="DOTNETHOME" />
</BootstrapperApplicationData>
```