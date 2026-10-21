# Convert-Image

## SYNOPSIS
Converts images to JPEG, PNG, WebP, AVIF, HEIC, JPEG XL, TIFF, BMP or GIF.

## SYNTAX

### Path (Default)
```
Convert-Image [-Path] <String[]> -Format <String> [-Quality <Int32>] [-DestinationPath <String>]
 [-StripMetadata] [-Force] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### LiteralPath
```
Convert-Image -LiteralPath <String[]> -Format <String> [-Quality <Int32>] [-DestinationPath <String>]
 [-StripMetadata] [-Force] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Converts one or more image files into the format given in -Format using the bundled
Magick.NET library.
Every format Magick.NET can read is accepted as source (HEIC/HEIF,
JPEG, PNG, WebP, AVIF, TIFF, ...); the source format is detected from the file content.
Works on Windows, Linux and macOS without installing any codecs, except for HEIC
output, which is written with the HEVC encoder of the operating system (see NOTES).
The EXIF orientation is applied to the pixels so the result is always upright.
Returns
a FileInfo object for every written file, the same object Get-Item returns, so it can
be piped into the next cmdlet also when its name contains wildcard characters.

The output file gets the source file's base name and the extension of the format
(.jpg, .png, .webp, .avif, .heic, .jxl, .tif, .bmp, .gif) and is written next to the
source or into -DestinationPath.
The image is written to a temporary file in the target
folder first and then moved over the target, so a failed or stopped (Ctrl+C)
conversion never leaves a truncated file or the temporary file behind.

Errors about a file are non-terminating and processing continues with the next file;
use -ErrorAction Stop to stop at the first one.
Every error has a stable error id:
PathNotFound (for a wildcard pattern that matches nothing the message names a drive or
folder that does not exist, a folder part that is a file, a folder part with wildcards
that no folder (or only a hidden one) matches or, when the folder exists, says that
wildcards skip hidden files and, for a pattern with [ or ], that these are wildcard
characters and how to match them; for a PSDrive that is not global see NOTES),
InvalidWildcardPattern (a -Path that is not a
valid wildcard pattern, e.g.
'a\[.jpg'; use -LiteralPath), UnsupportedProvider (an
input that is not a file system path; one error per input, also for a pattern that
matches several items of another provider), TargetIsSource (the target would
overwrite the source file), DuplicateTarget (two sources of one call map to the same
target), TargetExists, ConfirmationFailed (-Confirm, or a $ConfirmPreference of the
caller, asks for a confirmation that the host cannot show, e.g.
in pwsh
-NonInteractive; use -Confirm:$false), ImageReadFailed and ImageWriteFailed.
The
target object of an error is the source file; for PathNotFound, InvalidWildcardPattern
and UnsupportedProvider it is the input as given.
-Force never overwrites the source
file or a file written earlier in the same call, also not when the folder is reached
through another path (a junction, a symbolic link, a subst or mapped drive, a UNC
path).
Folders in the input (e.g.
from Get-ChildItem -Recurse) are skipped, and a file
given more than once is converted once.

A -DestinationPath that cannot name a folder is a parameter error: it stops the whole
call with one terminating error before any file is read, also with -WhatIf, and
try/catch catches it without -ErrorAction Stop; $Error[0] holds the error record, while
-ErrorVariable holds the exception, whose ErrorRecord property has the record.
The ids
are InvalidDestinationPath (white space only, an unknown drive or provider, a
drive-qualified path that climbs above the root of its drive such as Temp:\..\x, invalid
characters, on Windows also a colon after the drive such as C:\x:y, a PSDrive that is
not global, see NOTES), UnsupportedProvider (not a file system path) and
DestinationNotDirectory (the path or one of its parent folders is an existing file, a
junction or symbolic link whose target does not exist, or a link that cannot be
resolved, such as one that points to itself); the target object is the -DestinationPath
value as given.
-Format Heic on a computer without a working HEVC encoder stops the call
the same way with HeicEncoderNotAvailable (category NotInstalled, target object the
-Format value); the message says what to install.
A relative path that climbs above the
root of its drive stays at the root, as in other PowerShell cmdlets.
A folder that does
not exist yet is created when the first file is written; when that fails (no permission,
a read-only file system), or the folder cannot be written to, each file gets an
ImageWriteFailed error.

## EXAMPLES

### EXAMPLE 1
```
Convert-Image -Path .\IMG_1234.HEIC -Format Jpeg
```

Converts IMG_1234.HEIC to IMG_1234.jpg in the same folder.

### EXAMPLE 2
```
Convert-Image -Path C:\Pictures\*.png -Format WebP -Quality 80 -DestinationPath C:\Pictures\web
```

Converts all PNG files in C:\Pictures to WebP files with quality 80 in C:\Pictures\web.

### EXAMPLE 3
```
Get-ChildItem -Path ~/Photos -Recurse -File | Convert-Image -Format Avif -StripMetadata -WhatIf
```

Shows which files would be converted to AVIF without metadata, without writing anything.

### EXAMPLE 4
```
Convert-Image -LiteralPath '.\Holiday [2026].jpg' -Format Png -Force
```

Converts a file whose name contains wildcard characters and overwrites an existing
'Holiday [2026].png'.

### EXAMPLE 5
```
Get-ImageInfo -Path .\*.heic | Where-Object -Property Width -GT 4000 | Convert-Image -Format Jpeg -Quality 85
```

Converts only the HEIC photos wider than 4000 pixels; the objects of Get-ImageInfo bind
-LiteralPath through their PSPath property.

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

### -Format
The output format: Jpeg, Png, WebP, Avif, Heic, Jxl (JPEG XL), Tiff, Bmp or Gif.
Heic
needs the HEVC encoder of the operating system (see NOTES).

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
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
The ICC colour profile is kept, so photos that carry one (as iPhone photos do,
e.g.
Display P3) keep their colours; lossy Jxl output stores no ICC profile and gets
sRGB pixels instead, and a grey image with a grey profile gets sRGB pixels in WebP,
Avif, Heic, Bmp and Gif output, with the sRGB profile except in Gif.
A profile that
cannot be applied or written, or does not match the pixels, can be left out (see NOTES).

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
Metadata kept in the output without -StripMetadata, with the bundled Magick.NET build:

- Jpeg, Png: EXIF, XMP, IPTC, ICC colour profile and comments.
- WebP, Avif: EXIF, XMP and ICC colour profile; no IPTC, no comments.
- Heic: EXIF, XMP and ICC colour profile on Windows and Linux; on macOS no EXIF and no
  XMP (ImageIO takes no EXIF block), so a warning is written there as for Tiff, and the
  ICC colour profile is kept, except sRGB, which ImageIO stores as nclx colour
  information.
No IPTC, no comments.
- Jxl: EXIF and XMP; the ICC colour profile only at -Quality 100 (lossless); no IPTC,
  no comments.
- Tiff: XMP, IPTC, ICC colour profile and comments; no EXIF.
- Gif: IPTC, ICC colour profile and comments; no EXIF, no XMP.
Browsers ignore an ICC
  profile in a GIF file, also an RGB one, and show its pixels as sRGB.
- Bmp: ICC colour profile only.

The colours are kept when the source carries an ICC profile, as iPhone photos do.
A
HEIC or AVIF source that signals its colours only through nclx/CICP (no ICC profile)
with primaries other than sRGB/BT.709 (e.g.
Display P3 or BT.2020, also HDR with PQ or
HLG) is converted without colour conversion, so its colours look less saturated; Avif
output keeps the CICP values.

Lossy Jxl output (-Quality below 100) is always sRGB: the bundled JPEG XL encoder
stores an ICC colour profile only in lossless files.
The pixels of a source with an ICC
profile (e.g.
Display P3 or Adobe RGB) are therefore converted to sRGB first, with and
without -StripMetadata, so the photo looks the same; colours outside sRGB are clipped.
Use -Quality 100 or Avif to keep a wide gamut.
-Verbose reports the conversion.
A
profile made for other pixels (see below) is ignored here: the pixels are written
unchanged.
Chrome shows a lossless Jxl file whose profile describes its tone curve as a
table (e.g.
Photoshop's 'Dot Gain 20%' grey profiles) without colour management;
Firefox applies such a profile, and profiles with gamma or parametric curves (Adobe
RGB, Display P3) work in both.

Bytes after the size the header of an ICC profile declares are not part of the profile
(Samsung Galaxy HEIC photos, for example, have two zero bytes there, and so do JPEGs
converted from them).
The profile is written without them in every output format, with
unchanged colours; -Verbose says so.
The Png encoder refuses a profile with such bytes.

An ICC profile that the colour engine cannot apply, because it is damaged (e.g.
cut
short inside its tag data) or names an unknown colour space, is left out of every
output; -Verbose says so.
Viewers ignore it in the source, Png and lossless Jxl output
could not be written with it, and Chrome and Edge would not display an Avif that
carries it.
A profile that the colour engine can apply but the Png or lossless Jxl
encoder cannot write (e.g.
a version 4 profile whose length is not a multiple of 4, a
header that declares a few more bytes than the profile has although all its tags are
complete, or, for Jxl, a rendering intent above 3) is left out of that output only,
so the file is still written; -Verbose says so.

Grey images with a grey ICC profile (e.g.
Photoshop's 'Dot Gain 20%' or
'Gray Gamma 1.8', scanned greyscale) keep their grey pixels and the profile in Jpeg,
Png, Tiff and lossless Jxl output.
WebP, Avif, Heic, Bmp and Gif store grey pixels as
RGB, for which a grey profile is not valid (browsers would show the WebP and Gif with
wrong grey levels, Chrome and Edge would not display the Avif, Firefox would show the
Bmp black), so the pixels are converted to sRGB first, with and without -StripMetadata;
-Verbose reports it.
This includes a grey JPEG XL with a grey profile (e.g.
lossless Jxl
output of such an image), which ImageMagick reads as RGB.

A profile made for other pixels is not valid: viewers ignore a grey profile in a colour
image, and browsers (Chrome, Edge, Firefox) apply an RGB profile to the pixels of a grey
JPEG, while Windows (Photos, Explorer) rejects it and shows the grey levels unmanaged.
Such a profile is kept, except where the output could not be written or would look
different with it: it is left out of lossless Jxl output and, as a grey profile on
colour pixels, out of Avif, Heic and Bmp output, and out of Jpeg, Png and Tiff output
when the colour pixels are all neutral grey (these formats store them as grey, for which
the grey profile would apply).
Images whose pixels are all neutral grey but that carry
an RGB profile (e.g.
a black-and-white photo exported in Adobe RGB) are stored as RGB in
Jpeg, Png and Tiff output, so the profile stays valid.

Tiff, Gif and Bmp output (and Heic output on macOS) cannot carry EXIF data (date taken,
camera, GPS location), so a warning is written for every source file with EXIF data
unless -StripMetadata is used.
After the orientation is applied, an EXIF thumbnail is removed (it would show rotated)
and the XMP orientation and pixel dimensions are updated.

CMYK images (e.g.
print JPEGs) stay CMYK with their colour profile in Jpeg and Tiff
output; for the other formats they are converted to sRGB through their CMYK profile.

Jpeg has no transparency: transparent and half-transparent pixels are placed on a white
background (paper white for a CMYK image).
So has Heic output on Windows, whose encoder
takes opaque pixels only.
The other formats keep the alpha channel (Gif has only fully
transparent and opaque pixels).

Only the first frame of an animated GIF or WebP, a multi-page TIFF or a HEIC file with
several images is converted; a warning 'Only the first of <N> frames is converted:
<path>' is written for every such source.
A source that ImageMagick can read but
reports as damaged (e.g.
a truncated JPEG, whose missing part becomes grey, or an
animated GIF cut off after its first frame, whose frames cannot be counted then) is
converted with the warning 'The image may be damaged (<reasons>): <path>'.
A JPEG that
lacks only its end marker gets this warning as well, although its pixels are complete:
the decoder reports it like a file that is cut off.
Other ImageMagick warnings about a
source go to the verbose stream.

Like a compiled cmdlet, Convert-Image follows the preference variables of its caller
($WhatIfPreference, $ConfirmPreference, $ErrorActionPreference, $WarningPreference,
$InformationPreference, $VerbosePreference, $DebugPreference) also when they are set in
a script or function scope: a function with SupportsShouldProcess that is called with
-WhatIf passes it on, and $ErrorActionPreference = 'Stop' in a script makes the first
error terminating.
A common parameter given to Convert-Image itself wins.

Separate calls or processes that write the same target file at the same time without
-Force are not coordinated: on Windows the later one fails with TargetExists or
ImageWriteFailed; on Linux and macOS both can succeed and the later file replaces the
earlier one, because the final move checks for an existing file and then renames,
which is not atomic there.
With -Force the later file replaces the earlier one on every
platform.
Give parallel conversions different destination folders.

PSDrives that are not global cannot be used: a script module resolves paths in its own
session state, which sees only the global drives (a limitation of the PowerShell
engine; Microsoft.PowerShell.Archive behaves the same).
A drive created with New-PSDrive
without -Scope Global inside a function (also by a script dot-sourced there), at the
top of a script run by its path or with & (.\setup.ps1, & .\setup.ps1), or in another
module therefore fails in -Path and -LiteralPath with PathNotFound and in
-DestinationPath with InvalidDestinationPath, and so does a relative input path while
the current location is on such a drive; the message names the drive and its root.
Create the drive with New-PSDrive -Scope Global, or use the file system path.
A drive
created at the prompt, in the profile, at the top level of pwsh -File or by a script
dot-sourced there (.
.\setup.ps1) is global and works.
When such a drive has the name
of a global drive, the module would read and write on the global drive instead, so it
fails the same way and the message names both roots; for a drive of another provider
the message says that only file system paths are supported.
Files piped from
Get-ChildItem or Get-Item on such a drive work, because their PSPath holds the file
system path, and so does a relative -DestinationPath; strings and the output of
Resolve-Path (which has no PSPath) do not.

HEIC output: the bundled Magick.NET build has no HEVC encoder, and the module ships none
(HEVC is covered by patent pools; shipping an encoder would pass their licensing duties
on to every user).
-Format Heic uses the encoder of the operating system: on Windows the
HEIF encoder of WIC with the 'HEVC Video Extensions' from the Microsoft Store
(Windows 10 1809 or later); on Linux the libheif of the distribution with its HEVC
encoder x265, built in or as a plugin (e.g.
sudo apt install libheif1
libheif-plugin-x265 on Ubuntu 24.04; about_PSImageConverter lists other distributions);
on macOS ImageIO (every macOS that runs PowerShell 7.4, on a Mac with an HEVC encoder).
Whether it works is checked once per process with a small test image; when it does not,
the call stops with HeicEncoderNotAvailable before any file is read, and an encoder
installed afterwards needs a new PowerShell session.
-Format Avif stores the image in
the same HEIF container with the royalty-free AV1 codec and needs nothing installed.
The
pixels are passed to the encoder as 8-bit RGB (RGBA where alpha is kept) after the
orientation is applied, with EXIF orientation 1; EXIF and XMP are stored as they are.
An
image the encoder rejects (on Windows a side longer than 22528 pixels; on Linux a side
longer than 32768 pixels, one shorter than 32 pixels while the other is longer than
4096, or an image whose slices stay larger than Magick.NET reads even in 13 slices)
fails that file with ImageWriteFailed; which sizes ImageIO rejects on macOS is not
checked yet.
Windows' own viewer (Photos, Explorer) does not show a HEIC image with a
side shorter than 8 pixels, whichever program wrote it, and ignores the alpha channel of
HEIC files; see Get-Help ConvertTo-Heic -Full for the Linux files it does not open.

## RELATED LINKS



