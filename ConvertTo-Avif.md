# ConvertTo-Avif

## SYNOPSIS
Converts images to AVIF.

## SYNTAX

### Path (Default)
```
ConvertTo-Avif [-Path] <String[]> [-Quality <Int32>] [-DestinationPath <String>] [-StripMetadata] [-Force]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### LiteralPath
```
ConvertTo-Avif -LiteralPath <String[]> [-Quality <Int32>] [-DestinationPath <String>] [-StripMetadata] [-Force]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Converts one or more image files of any format Magick.NET can read (HEIC/HEIF, JPEG,
PNG, WebP, TIFF, ...) to AVIF files with the extension .avif.
AVIF uses the same
container as HEIC with the royalty-free AV1 codec, whose encoder comes with the module,
so it works where ConvertTo-Heic finds no HEVC encoder of the operating system.
This is
Convert-Image -Format Avif: all files of one call go through a single Convert-Image
call, so output names, -Force, -WhatIf, the metadata handling and the error ids are the
same, and errors are reported as coming from Convert-Image (FullyQualifiedErrorId
'<Id>,Convert-Image').
Only a -DestinationPath that cannot name a folder is reported by
ConvertTo-Avif itself, as one terminating error before any file is read.
A source that
is already an .avif file gets a TargetIsSource error unless -DestinationPath points to
another folder; the source is never overwritten.
Returns a FileInfo object for every
written file.

## EXAMPLES

### EXAMPLE 1
```
ConvertTo-Avif -Path .\IMG_1234.HEIC -Quality 70
```

Converts IMG_1234.HEIC to IMG_1234.avif with quality 70 in the same folder.

### EXAMPLE 2
```
Get-ChildItem -Path C:\Pictures -Filter *.jpg | ConvertTo-Avif -DestinationPath C:\Pictures\avif
```

Converts all JPEG files in C:\Pictures to AVIF files in C:\Pictures\avif.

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
*.heic).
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
The AVIF quality from 1 to 100.
Default 90; lower values give smaller files.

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
AVIF output keeps EXIF, XMP and the ICC colour profile unless -StripMetadata is used;
IPTC data and comments are not written.
See Get-Help Convert-Image -Full for the other
formats, sources with several frames or damaged data, the preference variables of the
caller, parallel conversions and PSDrives that are not global.

## RELATED LINKS



