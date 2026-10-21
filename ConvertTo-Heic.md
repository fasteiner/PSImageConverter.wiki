# ConvertTo-Heic

## SYNOPSIS
Converts images to HEIC with the HEVC encoder of the operating system.

## SYNTAX

### Path (Default)
```
ConvertTo-Heic [-Path] <String[]> [-Quality <Int32>] [-DestinationPath <String>] [-StripMetadata] [-Force]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### LiteralPath
```
ConvertTo-Heic -LiteralPath <String[]> [-Quality <Int32>] [-DestinationPath <String>] [-StripMetadata] [-Force]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Converts one or more image files of any format Magick.NET can read (JPEG, PNG, WebP,
AVIF, TIFF, HEIC/HEIF, ...) to HEIC files with the extension .heic.
The module ships no
HEVC encoder (HEVC is covered by patent pools; shipping an encoder would pass their
licensing duties on to every user); it uses the one of the operating system: on Windows
the HEIF encoder of WIC with the 'HEVC Video Extensions' from the Microsoft Store
(Windows 10 1809 or later), on Linux the libheif of the distribution with its HEVC
encoder x265, built in or as a plugin (e.g.
sudo apt install libheif1
libheif-plugin-x265 on Ubuntu 24.04; about_PSImageConverter lists other distributions),
on macOS ImageIO (every macOS that runs PowerShell 7.4, on a Mac with an HEVC encoder).
When that encoder is missing or does not work, the call stops before any file is read
with one terminating error HeicEncoderNotAvailable (category NotInstalled, target object
'Heic'), also with -WhatIf; the message says what to install.
ConvertTo-Avif writes the
royalty-free AV1 codec into the same HEIF container and needs nothing installed.
This is Convert-Image -Format Heic: all files of one call go through a single
Convert-Image call, so output names, -Force, -WhatIf, the metadata handling and the
error ids are the same, and errors are reported as coming from Convert-Image
(FullyQualifiedErrorId '<Id>,Convert-Image').
Only a -DestinationPath that cannot name
a folder and a missing encoder are reported by ConvertTo-Heic itself, as one terminating
error before any file is read.
A source that is already a .heic file gets a
TargetIsSource error unless -DestinationPath points to another folder; the source is
never overwritten.
Returns a FileInfo object for every written file.

## EXAMPLES

### EXAMPLE 1
```
ConvertTo-Heic -Path .\IMG_1234.jpg -Quality 80
```

Converts IMG_1234.jpg to IMG_1234.heic with quality 80 in the same folder.

### EXAMPLE 2
```
Get-ChildItem -Path C:\Pictures -Filter *.png | ConvertTo-Heic -DestinationPath C:\Pictures\heic
```

Converts all PNG files in C:\Pictures to HEIC files in C:\Pictures\heic.

## PARAMETERS

### -DestinationPath
The folder the converted files are written to.
Defaults to the folder of each source
file.
The folder is created if it does not exist; a folder that cannot be created or
written to fails each file with ImageWriteFailed.
Only file system paths are supported:
a value that cannot name a folder (unknown drive, another provider, invalid characters,
an existing file or a link without target or that cannot be resolved on the way) stops
the call with one terminating error.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Force
Overwrites output files that existed before the call, also read-only or hidden ones.
Never overwrites the source file or a file written earlier in the same call.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -LiteralPath
One or more image files to convert, used exactly as written (no wildcards).
Accepts
pipeline input from Get-ChildItem / Get-Item, the conversion cmdlets and Get-ImageInfo
through the PSPath property.
Aliases: PSPath, LP.

```yaml
Type: String[]
Parameter Sets: LiteralPath
Aliases: PSPath, LP

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Path
One or more image files to convert.
Wildcards are supported (e.g.
*.jpg).
Accepts
pipeline input from strings.

```yaml
Type: String[]
Parameter Sets: Path
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: True
```

### -Quality
The HEIC quality from 1 to 100.
Default 90; lower values give smaller files.
It is
passed to the encoder of the operating system on its own scale (WIC and ImageIO 0.01 to
1.0, libheif 1 to 100); 100 is not lossless.
At 90 the files are larger than JPEG files
at 90 (about 1.1 to 2 times on Windows, 2.4 to 3.4 times with x265 on Linux); 60 to 80
gives about the size of JPEG at 90.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: 90
Accept pipeline input: False
Accept wildcard characters: False
```

### -StripMetadata
Removes EXIF (including the GPS location) and XMP metadata from the output.
The ICC
colour profile is kept, so photos that carry one keep their colours; grey images with a
grey profile get sRGB pixels instead (see Get-Help Convert-Image -Full).

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### System.String
### System.IO.FileInfo
### PSImageConverter.ImageInfo
### Strings bind to -Path, so wildcards in them are expanded. Objects with a PSPath property
### bind to -LiteralPath: files from Get-ChildItem or Get-Item, the files returned by the
### conversion cmdlets and the objects returned by Get-ImageInfo.
## OUTPUTS

### System.IO.FileInfo
### One object per written file, as Get-Item returns it (with the PSPath property). Nothing
### is returned with -WhatIf or for a file that fails.
## NOTES
What HEIC output keeps unless -StripMetadata is used depends on the encoder:

- Windows: EXIF, XMP and the ICC colour profile.
The encoder takes opaque pixels only,
  so transparent pixels are placed on a white background, as for Jpeg.
Images with a
  side longer than 22528 pixels fail with ImageWriteFailed.
- Linux: EXIF, XMP, the ICC colour profile and the alpha channel.
Images with a side
  longer than 32768 pixels (libheif would not read the file back), or with a side
  shorter than 32 pixels and the other longer than 4096, fail with ImageWriteFailed.
An
  image is encoded as one HEVC slice; only when that slice is larger than 15,000,000
  bytes (Magick.NET reads slices up to 16 MiB; a photo with much detail from about 25
  megapixels) is it encoded again in up to 13 slices, and when even those are too large,
  it fails with ImageWriteFailed.
Several slices are stored as one extent (part) of the
  file, as Windows' own viewer needs; it does not open files with a side longer than
  16384 pixels.
- macOS: no EXIF and no XMP (a warning is written for a source with EXIF data); the
  alpha channel and the ICC colour profile are kept, except sRGB, which ImageIO stores
  as nclx colour information instead of a profile.
Which image sizes ImageIO rejects is
  not checked yet.

IPTC data and comments are not written.
EXIF and XMP are stored as they are, so a block
another program could not parse is kept, as in the other output formats; the EXIF
orientation of the output is 1, because the pixels are already upright.
Windows' own
viewer (Photos, Explorer) does not show a HEIC image with a side shorter than 8 pixels,
whichever program wrote it, and ignores the alpha channel of HEIC files.
The check
whether the encoder works runs once per PowerShell process; after installing an encoder,
start a new session.
See Get-Help Convert-Image -Full for the other formats, sources
with several frames or damaged data, the preference variables of the caller, parallel
conversions and PSDrives that are not global.

## RELATED LINKS



