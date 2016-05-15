Chocolatey will execute scripts from "tools" folder inside *.nupkg.

We are going to generate next scripts:
chocolateyInstall.ps1
chocolateyUninstall.ps1

In order to do it next NuGet packages required (dnxcore50):
NuGet.Packaging: 3.4.3

Sample C# code:
```csharp
using System.IO;
using NuGet.Frameworks;
using NuGet.Packaging;
using NuGet.Packaging.Core;
using NuGet.Versioning;

namespace NugetExperiments
{
    class Program
    {
        static void Main(string[] args)
        {
            var metadata = new ManifestMetadata
            {
                Authors = new[] { "nitridan" },
                // Used for dependencies
                Version = new NuGetVersion(1, 0, 0),
                // Used to install
                Id = "GtkSharp",
                // Supports markdown
                Description = "Gtk sharp package",
                // Will be displayed in UI
                Title = "Gtk Sharp",
                // Actual dependencies (no framework restriction must be applied for chocolatey)
                DependencyGroups = new []
                {
                    new PackageDependencyGroup(NuGetFramework.AnyFramework, new []
                    {
                        new PackageDependency("somedep", VersionRange.All) 
                    })
                }
            };

            var builder = new PackageBuilder();
            builder.PopulateFiles(string.Empty, new[] { new ManifestFile {
                Source = @"C:\dev\gtk-sharp-2.12.30.msi",
                Target = "gtk-sharp-2.12.30.msi" } });
            builder.Populate(metadata);
            using (var stream = File.OpenWrite(@"C:\dev\nugetsample.nupkg"))
            {
                builder.Save(stream);
            }
        }
    }
}
```