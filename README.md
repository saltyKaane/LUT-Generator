# Film Stock Profile Generator

A powerful web-based tool for generating authentic film stock emulation presets for Lightroom and other professional editing software. Create XMP presets and 3D LUTs based on classic film stocks with customizable adjustments for push/pull processing, grain, expiration effects, and cross-processing.

![Film Stock Generator](https://img.shields.io/badge/version-1.0.0-orange) ![License](https://img.shields.io/badge/license-MIT-blue)

## Features

### 🎞️ Film Stock Library
- **17 Authentic Film Emulations** including:
  - **Color Negative**: Kodak Portra (160/400/800), Ektar 100, Gold 200, UltraMax 400, Fuji Superia 400, Pro 400H
  - **Slide Film**: Fuji Velvia (50/100), Provia 100F, Kodak Ektachrome 100
  - **Black & White**: Kodak Tri-X 400, T-Max 400, Ilford HP5 Plus, Pan 400
  - **Special Effects**: CineStill 800T, CineStill 50D, Lomochrome Purple

### 🎨 Advanced Adjustments
- **Push/Pull Processing** (-2 to +2 stops)
  - Simulates over/underexposing and compensating in development
  - Affects contrast, grain, and saturation authentically
- **Grain Control** (0-100)
  - Adjustable film grain texture and size
  - Scales naturally with grain amount
- **Film Expiration Effects** (Fresh, Slightly Aged, Expired, Very Expired)
  - Characteristic green/cyan shadow cast
  - Reduced contrast and color shifts
  - Haze and degradation effects
- **Cross-Processing** (Off to Extreme)
  - Simulates developing film in wrong chemistry
  - High contrast with unusual color shifts
  - Crushed blacks and blown highlights

### 📦 Export Formats
- **XMP Presets** - For Adobe Lightroom Classic & Lightroom CC
- **.cube LUTs** - For DaVinci Resolve, Premiere Pro, Final Cut Pro, Photoshop, After Effects, and more
- **Batch Export** - Generate multiple film stocks at once

## Installation

### Quick Start
1. Download `film_stock_generator.html`
2. Open in any modern web browser (Chrome, Firefox, Safari, Edge)
3. No installation or dependencies required!

### Alternative: Run Locally
```bash
# Clone the repository
git clone https://github.com/yourusername/film-stock-generator.git

# Navigate to directory
cd film-stock-generator

# Open in browser
open film_stock_generator.html
# or
start film_stock_generator.html  # Windows
xdg-open film_stock_generator.html  # Linux
```

## Usage

### Basic Workflow

1. **Select a Film Stock**
   - Click any film from the sidebar
   - View detailed characteristics and description
   - Hold `Ctrl/Cmd` to select multiple films for batch export

2. **Adjust Settings** (Optional)
   - Fine-tune push/pull processing
   - Add grain texture
   - Apply expiration effects
   - Enable cross-processing

3. **Generate & Export**
   - Click "Generate XMP Preset" for Lightroom
   - Click "Generate .cube LUT" for video editors
   - Click "Generate Both" for complete package

### Installing XMP Presets in Lightroom

#### Method 1: Import (Recommended)
1. Open Lightroom Classic or Lightroom CC
2. Go to `File → Import Develop Profiles and Presets`
3. Select your downloaded `.xmp` file(s)
4. Presets appear in the Presets panel under "User Presets"

#### Method 2: Manual Installation
**Windows:**
```
C:\Users\[YourName]\AppData\Roaming\Adobe\CameraRaw\Settings\
```

**macOS:**
```
~/Library/Application Support/Adobe/CameraRaw/Settings/
```

Place `.xmp` files in this directory and restart Lightroom.

### Using .cube LUTs

#### Lightroom Classic (Limited Support)
1. Create folder: `C:\Users\[Name]\AppData\Roaming\Adobe\CameraRaw\Settings\LUTs\` (Windows)
   or `~/Library/Application Support/Adobe/CameraRaw/Settings/LUTs/` (macOS)
2. Place `.cube` files in LUTs folder
3. Restart Lightroom
4. Access via: Color Grading panel → Look dropdown

**Note:** For full LUT support, use video editing software or RawTherapee.

#### DaVinci Resolve
1. Right-click on clip → `3D LUT → Load 3D LUT`
2. Select your `.cube` file
3. Adjust strength as needed

#### Premiere Pro
1. Lumetri Color panel → Creative tab
2. Look dropdown → Browse
3. Select your `.cube` file

#### RawTherapee
1. Color tab → Film Simulation
2. Click folder icon
3. Load `.cube` file directly

## Film Stock Guide

### Portrait Photography
- **Kodak Portra 400** - Warm, natural skin tones with slight pink cast
- **Kodak Portra 160** - Ultra-fine grain, accurate skin tones
- **Fuji Pro 400H** - Soft, muted with green-blue cast (wedding favorite)

### Landscape Photography
- **Fuji Velvia 50** - Extremely saturated, vivid colors
- **Kodak Ektar 100** - Punchy colors, micro-fine grain
- **Fuji Velvia 100** - Slightly less saturated than Velvia 50

### Street Photography
- **Kodak Tri-X 400** - Classic high-contrast B&W
- **Kodak Gold 200** - Warm, golden nostalgic tones
- **Ilford HP5 Plus** - Smooth B&W with rich tonality

### Night Photography
- **CineStill 800T** - Tungsten balanced with red halation glow
- **Kodak Portra 800** - High ISO with maintained Portra look

### Creative/Experimental
- **Lomochrome Purple** - Green-to-purple color shifts
- **Cross-Processing** - Apply to any film for unusual looks

## Advanced Tips

### Push Processing Examples
- **Portra 400 pushed +1 stop**: More contrast, slightly grainier (simulates shooting at ISO 800)
- **Tri-X 400 pushed +2 stops**: High contrast, gritty street photography look
- **HP5 Plus pulled -1 stop**: Soft, low-contrast fine art look

### Expired Film Aesthetics
- Set expiration to "Expired" or "Very Expired" for authentic vintage looks
- Works great with Kodak Gold 200 or Superia 400
- Adds characteristic green shadows and reduced saturation

### Cross-Processing
- Try on Velvia 50 for extreme color shifts
- Use "Subtle" on Portra for fashion editorial looks
- "Extreme" on any slide film for experimental art

### Batch Workflow
1. Hold `Ctrl/Cmd` and select 5-10 favorite films
2. Adjust settings once (applies to all)
3. Click "Download All Selected"
4. Import entire collection to Lightroom at once

## Technical Details

### XMP Preset Parameters
- White Balance (Temperature/Tint)
- Exposure/Contrast adjustments
- Tone curve modifications
- HSL (Hue/Saturation/Luminance) shifts
- Color Grading
- Split Toning (for expiration effects)
- Grain simulation
- Compatible with Lightroom Classic 7.3+ and Lightroom CC

### .cube LUT Specifications
- Format: 3D LUT (cube format)
- Resolution: 33×33×33 (industry standard)
- Color transformations applied:
  - Temperature/tint shifts
  - Contrast curves
  - Exposure compensation
  - Saturation adjustments
  - HSL color grading
  - Expired film green shadow cast
- Compatible with all major video/photo editing software

## Browser Compatibility

- ✅ Chrome/Edge (Recommended)
- ✅ Firefox
- ✅ Safari
- ✅ Opera
- ⚠️ Internet Explorer (Not supported)

## Requirements

- Modern web browser with JavaScript enabled
- No internet connection required (runs entirely offline)
- No installation or dependencies

## Roadmap

- [ ] Custom film stock creation
- [ ] HaldCLUT import/export
- [ ] Tone curve editor
- [ ] Color grading presets
- [ ] Mobile-optimized interface
- [ ] Direct integration with photo editing APIs

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Film stock characteristics based on real-world film photography experience
- Color science inspired by actual film chemistry and development processes
- Special thanks to the film photography community for preserving analog aesthetics

## Support

For issues, questions, or feature requests, please open an issue on GitHub.

## Author

Created with ❤️ for film photography enthusiasts and digital artists who appreciate the analog aesthetic.

---

**Note:** This tool creates approximations of film stocks using digital adjustments. Results may vary depending on your source images and editing software. For best results, shoot RAW and apply presets as a starting point for further refinement.