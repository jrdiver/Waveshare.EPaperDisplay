# Waveshare.EPaperDisplay
Library for .NET 11 using `SkiaSharp` to control Waveshare E-Paper Displays (pure cross-platform Linux/SBC support, no `System.Drawing.Common` dependency).

This fork of the library has been updated to work on newer Raspberry Pi OS versions after the SPI updates that prevented the old approach from working, using `System.Device.Gpio` (`libgpiod`) and pure `SkiaSharp` rendering. It also adds partial refresh and 4-level grayscale (`DisplayImage4Gray`) support on `WaveShare7In5_V2`.

Currently supported Models:
- Waveshare 7.5inch e-Paper (B)
- Waveshare 7.5inch e-Paper V2
- Waveshare 7.5inch e-Paper V2 (B)
- Waveshare 5.65inch e-Paper (F)

## Based on:

Specification from:
- https://www.waveshare.com/w/upload/2/29/7.5inch_e-paper-b-Specification.pdf
- https://www.waveshare.com/w/upload/6/60/7.5inch_e-Paper_V2_Specification.pdf
- https://www.waveshare.com/w/upload/4/44/7.5inch_e-Paper_B_V2_Specification.pdf
- https://www.waveshare.com/w/upload/7/7a/5.65inch_e-Paper_(F)_Sepecification.pdf

C Example Code from:
https://github.com/waveshare/e-Paper/tree/master/RaspberryPi_JetsonNano/c

## Upstream NuGet Package:

https://www.nuget.org/packages/eXoCooLd.Waveshare.EPaperDisplay/

## Usage

```csharp
using SkiaSharp;
using Waveshare;
using Waveshare.Devices;

public static void Main()
{
    const string fileName = "yourImage.png";
    using var bitmap = SKBitmap.Decode(fileName);

    using var ePaperDisplay = EPaperDisplay.CreateSKBitmap(EPaperDisplayType.WaveShare7In5_V2);
    if (ePaperDisplay == null)
        return;

    ePaperDisplay.Clear();
    ePaperDisplay.WaitUntilReady();

    // Full 1-bit refresh (with optional Floyd-Steinberg dithering)
    ePaperDisplay.DisplayImage(bitmap, dithering: true);

    // Or 4-level grayscale on supported panels (e.g., 7.5" V2):
    // ePaperDisplay.DisplayImage4Gray(bitmap);

    // Or partial refresh on supported panels:
    // ePaperDisplay.DisplayImage(regionBitmap, dithering: false, partialRefresh: true, x: 0, y: 0);
}
```

## Example running on Raspberry Pi 3

![Screenshot](workingWithRaspberryPi.jpg)

## Notes on Setup
This fork of this library was tested on:
- Raspberry Pi 2
- Raspberry Pi OS 13 (Trixie) / Docker on Ubuntu 26.04 (`resolute`)
- SPI enabled in `raspi-config`
- `libgpiod` installed via `apt` (`libgpiod-dev` on Raspberry Pi OS Trixie, or `libgpiod3` on Ubuntu 26.04)
- 7.5inch e-Paper V2 panel

## License
[MIT](LICENSE)
