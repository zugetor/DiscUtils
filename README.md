
# DiscUtils HFS

This fork focuses exclusively on classic Macintosh media: it can open bare HFS+ volumes as well as classic HFS partitions that wrap an HFS+ payload. Everything else from the original DiscUtils project has been stripped away or is considered out of scope.

## Supported Scenarios

- Detect an Apple Partition Map even when it uses non-512-byte blocks.
- Open Apple_HFS wrapper partitions and expose the embedded HFS+ allocation extents.
- Mount standalone HFS+ partitions or wrapped HFS+ volumes with `HfsPlusFileSystem` for browsing and extraction.

## Quick Start

```csharp
using (Stream raw = File.OpenRead(@"image.dmg"))
using (var disk = new DiscUtils.Raw.Disk(raw, Ownership.None))
{
    var partitions = new PartitionMap(disk.Content).Partitions;
    var target = partitions.Single(p => p.TypeAsString == "Apple_HFS");

    using (var hfsPlus = new HfsPlusFileSystem(target.Open()))
    using (Stream stream = hfsPlus.OpenFile("path/to/file", FileMode.Open))
    {
        // read bytes from the embedded HFS+ file
    }
}
```

## Notes

- The fork targets .NET Standard compatible platforms; other DiscUtils subsystems were removed.
- Tests that depend on large proprietary disk images.
- Use your own media samples to validate behaviour; the library only guarantees support for HFS wrappers carrying HFS+ and HFS+.
- Based on the upstream work at https://github.com/DiscUtils/DiscUtils.
