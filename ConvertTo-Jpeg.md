# ConvertTo-Jpeg

## SYNOPSIS
Converts images to JPEG.

## SYNTAX

### Path (Default)
```
ConvertTo-Jpeg [-Path] <String[]> [-Quality <Int32>] [-DestinationPath <String>] [-StripMetadata] [-Force]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### LiteralPath
```
ConvertTo-Jpeg -LiteralPath <String[]> [-Quality <Int32>] [-DestinationPath <String>] [-StripMetadata] [-Force]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Converts one or more image files of any format Magick.NET can read (HEIC/HEIF, PNG,
WebP, AVIF, TIFF, ...) to JPEG files with the extension .jpg.
This is Convert-Image
-Format Jpeg: all files of one call go through a single Convert-Image call, so output
names, -Force, -WhatIf, the metadata handling and the error ids are the same, and errors
are reported as coming from Convert-Image (FullyQualifiedErrorId '<Id>,Convert-Image').
Only a -DestinationPath that cannot name a folder is reported by ConvertTo-Jpeg itself, as one
terminating error before any file is read.
A source that is already a .jpg file gets a
TargetIsSource error unless -DestinationPath points to another folder; the source is
never overwritten.
Returns a FileInfo object for every written file.

## EXAMPLES

### EXAMPLE 1
```
ConvertTo-Jpeg -Path .\IMG_1234.HEIC
```

Converts IMG_1234.HEIC to IMG_1234.jpg in the same folder.

### EXAMPLE 2
```
Get-ChildItem -Path C:\Pictures -Filter *.png | ConvertTo-Jpeg -Quality 80 -DestinationPath C:\Pictures\jpg
```

Converts all PNG files in C:\Pictures to JPEG files with quality 80 in C:\Pictures\jpg.

### EXAMPLE 3
```
ConvertTo-Jpeg -Path .\scans\*.jpg -Quality 60 -StripMetadata -DestinationPath .\small
```

Writes smaller copies of existing JPEG files without metadata into the folder small.
Without -DestinationPath every file would get a TargetIsSource error.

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
The JPEG quality from 1 to 100.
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
Removes EXIF (including the GPS location), XMP and IPTC metadata and comments from the
output.
The ICC colour profile is kept, so photos that carry one keep their colours
(see Get-Help Convert-Image -Full for sources without one).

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
JPEG output keeps EXIF, XMP, IPTC, the ICC colour profile and comments unless
-StripMetadata is used.
JPEG has no transparency: transparent and half-transparent
pixels (e.g.
of a PNG logo) are placed on a white background (paper white for a CMYK
image, which stays CMYK).
See Get-Help Convert-Image -Full for the other formats,
sources with several frames or damaged data, the preference variables of the caller,
parallel conversions and PSDrives that are not global.

## RELATED LINKS



