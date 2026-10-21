# ConvertFrom-Heic

## SYNOPSIS
Converts HEIC/HEIF images to JPEG, PNG, WebP, AVIF, HEIC, JPEG XL, TIFF, BMP or GIF.

## SYNTAX

### Path (Default)
```
ConvertFrom-Heic [-Path] <String[]> [-Format <String>] [-Quality <Int32>] [-DestinationPath <String>]
 [-StripMetadata] [-Force] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### LiteralPath
```
ConvertFrom-Heic -LiteralPath <String[]> [-Format <String>] [-Quality <Int32>] [-DestinationPath <String>]
 [-StripMetadata] [-Force] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Converts one or more HEIC/HEIF image files (e.g.
iPhone photos) into another image
format.
Checks that every source file has the extension .heic, .heif or .hif (any case)
and writes a NotHeicFile error for other files; files this call writes itself
(Get-ChildItem -Recurse into a -DestinationPath inside the tree) are skipped instead.
The conversion itself is done by Convert-Image, so output names, -Force, -WhatIf, the
metadata handling and the error ids are the same.
All files of one call go through a
single Convert-Image call, so two sources that map to the same target (IMG_1.heic and
IMG_1.heif) are detected, and errors are reported as coming from Convert-Image: the
errors Convert-Image finds (TargetExists, DuplicateTarget, ConfirmationFailed,
ImageReadFailed, ...) have the FullyQualifiedErrorId '<Id>,Convert-Image'.
ConvertFrom-Heic reports the checks it makes itself: PathNotFound,
InvalidWildcardPattern, UnsupportedProvider and NotHeicFile for the input paths, and a
-DestinationPath that cannot name a folder (InvalidDestinationPath, UnsupportedProvider,
DestinationNotDirectory), which stops the whole call with one terminating error before
any file is read, and so does -Format Heic on a computer without a working HEVC encoder
(HeicEncoderNotAvailable).
Returns a FileInfo object for every written file.

## EXAMPLES

### EXAMPLE 1
```
ConvertFrom-Heic -Path .\IMG_1234.HEIC
```

Converts IMG_1234.HEIC to IMG_1234.jpg in the same folder.

### EXAMPLE 2
```
ConvertFrom-Heic -Path C:\Pictures\*.heic -Format Png -DestinationPath C:\Pictures\png
```

Converts all HEIC files in C:\Pictures to PNG files in C:\Pictures\png.

### EXAMPLE 3
```
Get-ChildItem -Path ~/Photos -Filter *.heic -Recurse | ConvertFrom-Heic -Quality 80 -StripMetadata -Force
```

Converts all HEIC files recursively to JPEG with quality 80, removes the location data
and other metadata, and overwrites existing JPEG files.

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
Never overwrites a file written earlier in the same call.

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

### -Format
The output format: Jpeg (default), Png, WebP, Avif, Heic, Jxl (JPEG XL), Tiff, Bmp or
Gif.
Heic re-encodes with the HEVC encoder of the operating system (see Get-Help
ConvertTo-Heic), e.g.
at a lower -Quality into another -DestinationPath.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: Jpeg
Accept pipeline input: False
Accept wildcard characters: False
```

### -LiteralPath
One or more HEIC/HEIF files to convert, used exactly as written (no wildcards).
Accepts pipeline input from Get-ChildItem / Get-Item and Get-ImageInfo through the
PSPath property.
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
One or more HEIC/HEIF files to convert.
Wildcards are supported (e.g.
*.heic).
Accepts pipeline input from strings.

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
The quality from 1 to 100 used for the lossy formats Jpeg, WebP, Avif, Heic and Jxl.
Default 90.
Ignored for the other formats.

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
The ICC colour profile is kept, so photos that carry one (as iPhone photos do)
keep their colours; lossy Jxl output, and grey images with a grey profile in WebP,
Avif, Heic, Bmp and Gif output, get sRGB pixels instead (see Get-Help Convert-Image
-Full).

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
### bind to -LiteralPath: files from Get-ChildItem or Get-Item and the objects returned by
### Get-ImageInfo.
## OUTPUTS

### System.IO.FileInfo
### One object per written file, as Get-Item returns it (with the PSPath property). Nothing
### is returned with -WhatIf or for a file that fails.
## NOTES
See Get-Help Convert-Image -Full for the metadata each output format keeps, the handling
of transparency, several frames and damaged files, how the preference variables of the
caller apply, parallel conversions and PSDrives that are not global.

## RELATED LINKS



