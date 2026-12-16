# Sample Disc Burner

![Platform](https://img.shields.io/badge/Platform-Windows-0078D4)
![Language](https://img.shields.io/badge/Language-C%23-512BD4)
![Framework](https://img.shields.io/badge/.NET-8.0-512BD4)
![Version](https://img.shields.io/badge/Version-1.0-blue)

**Burn vintage sampler disc images directly to physical CDs, without converting their original filesystems.**

Sample Disc Burner is a simple Windows application designed for sample library images used by classic hardware and software samplers, including AKAI, Kurzweil, E-mu and Roland. It writes the original data sectors to a blank CD-R or CD-RW using the Windows IMAPI2 burning engine instead of creating a new ISO 9660, Joliet or UDF filesystem.

No ImgBurn, Virtual CloneDrive or additional NuGet packages are required.

## Features

- Drag and drop `.iso` and `.img` sample disc images.
- Automatically detect optical burners and blank CD media.
- Select the destination drive and burning speed.
- Preserve the original 2048-byte data sectors and native sampler filesystem.
- Check image size against available disc capacity.
- Automatically finalize the disc after writing.
- Optional full-session checksum verification.
- Live burning progress and timestamped logging.
- Copy or save the log for troubleshooting.
- Automatically eject the disc after a successful burn and verification, if enabled.

## Compatibility

The program supports **single-track, 2048-byte-per-sector data images**, regardless of whether they contain a standard ISO 9660 or a proprietary sampler filesystem.

| Sampler / software | Compatibility status |
| --- | --- |
| AKAI S1000 / S3000 | Intended support for compatible images; not individually verified |
| Kurzweil K2000 / K2500 | Intended support for compatible images; not individually verified |
| E-mu Emulator series | Intended support for compatible images; not individually verified |
| Roland samplers | Intended support for compatible images; not individually verified |
| Native Instruments Kontakt | Physical burned disc successfully read in a user test |
| CDXtract 4 | Compatibility has not yet been confirmed |

Compatibility depends on the original image format, optical drive, media and sampler. The application does not convert samples between sampler formats.

## How to use

1. Connect a physical CD/DVD burner to your computer.
2. Insert a new blank CD-R (recommended for vintage samplers) or CD-RW.
3. Launch Sample Disc Burner.
4. Drag and drop your sample disc image into the application, or click Browse.
5. Select the desired optical burner.
6. Choose a write speed, or leave it on Automatic to use the lowest reported supported speed.
7. Leave full verification and automatic eject enabled if desired.
8. Click **Burn sample CD** and confirm the operation.
9. Watch the live log and wait for writing, finalization and any enabled verification to complete.
10. Test the disc using your sampler or compatible sample-reading software.

## Why can't Windows Explorer open my sample CD?

Many vintage sampler CDs use proprietary filesystems that Windows Explorer cannot interpret. This does not necessarily mean the disc is damaged or empty.

A physical writable optical drive might display **Files Ready to Be Written to the Disc** or a staged `desktop.ini` file, while a read-only virtual drive might display **Windows can't access this disc**. Neither display is a reliable test of the recorded sample data.

Use a compatible sampler or sample-reading program and the burn verification result to check the disc. Do not format the disc or use Explorer's burning wizard to add files to it.

## System requirements

- 64-bit Windows with IMAPI2 support (Windows 10 or Windows 11 recommended).
- A compatible physical optical disc burner.
- Blank CD-R or CD-RW media.
- .NET 8 Desktop Runtime (x64) for framework-dependent builds; not required for a self-contained published build.

## Download

Open the repository's **Releases** tab for compiled builds when available. To build the program yourself, download or clone the source code.

## Build from source

1. Install Visual Studio 2026 with the **.NET desktop development** workload and .NET 8 SDK.
2. Open `SampleDiscBurner.sln`.
3. Select the **Release** configuration.
4. Choose **Build > Build Solution**, or press `Ctrl + Shift + B`.
5. Press `F5` to launch the program.

### Publish a portable Windows executable

Open Developer PowerShell in the directory containing `SampleDiscBurner.csproj` and run:

```powershell
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true
```

The output is normally located in:

```text
bin/Release/net8.0-windows/win-x64/publish/
```

Distribute the contents of the publish folder. A self-contained build does not require a separate .NET installation.

## Technical details and limitations

Sample Disc Burner uses C#, Windows Forms, .NET 8 and Microsoft's IMAPI2 API. The original image stream is passed directly to the disc-writing engine. Optional full verification compares a checksum of the recorded session against the input data.

- Only single-track 2048-byte data images are supported. Image validation is heuristic.
- Raw 2352/2448-byte sectors, BIN/CUE, audio CDs, mixed-mode and multitrack discs, compressed images, NRG and MDF are not supported.
- Original lead-in, pregap, subchannel and other raw physical disc information cannot be reconstructed from a cooked image.
- Blank media only: no erase, append, overwrite or overburn operations.
- Successful verification confirms recorded session data, not guaranteed compatibility with every sampler or optical drive.
- A failed or interrupted burn may leave a partially recorded or unusable disc.

## Reporting issues

When reporting a problem in the repository's Issues tab, include your Windows version, burner model, media type, image size and format, sampler/software name, and the saved burning log. Do not upload copyrighted sample libraries without permission.

## References

- [Microsoft IMAPI2: Write](https://learn.microsoft.com/en-us/windows/win32/api/imapi2/nf-imapi2-idiscformat2data-write)
- [Microsoft IMAPI2: Burn verification levels](https://learn.microsoft.com/en-us/windows/win32/api/imapi2/ne-imapi2-imapi_burn_verification_level)
- [Microsoft IMAPI2: Disc finalization](https://learn.microsoft.com/en-us/windows/win32/api/imapi2/nf-imapi2-idiscformat2data-put_forcemediatobeclosed)

---

Sample Disc Burner is an independent project and is not affiliated with AKAI, Kurzweil, E-mu, Roland, Native Instruments or Microsoft. Use only disc images you have permission to copy.
