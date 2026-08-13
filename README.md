# HH Goa 2026 — Frame & Builder ID Generator

A mobile-friendly, browser-based generator for creating branded **HH Goa 2026** social graphics from a user's photo.

The project provides two output formats:

- **Format A — PFP Frame:** places the uploaded photo inside the HH Goa 2026 circular profile-picture frame.
- **Format B — Builder Pass:** creates a vertical event-style builder card with the photo, name, role, builder title, and current project.

## ✨ Highlights

- Upload JPG, PNG, WebP, HEIC, or HEIF photos.
- Works with portrait, landscape, and different photo aspect ratios.
- Drag the photo to reposition it.
- Use the zoom control to fine-tune the crop.
- Generates the graphic locally in the browser using HTML Canvas.
- No account or signup is required.
- No application backend is required for normal image generation.
- Download the final result as a PNG.
- Share the generated graphic through the browser's native share sheet when supported.
- Falls back to downloading the image and opening a pre-filled X/Twitter composer.
- Responsive UI designed for mobile-first use.
- HH Goa visual language: tropical Goa, beach culture, neon, stickers, builder/developer aesthetics, and collectible event-card styling.

## 🎨 Design Theme

The interface and generated graphics use a cohesive HH Goa palette:

- Deep tropical green / near-black
- Warm cream / paper
- Coral pink
- Sunset orange
- Goa yellow
- Electric cyan
- Lime accents

The visual direction combines:

> Goa travel poster + tropical beach festival + hacker/developer culture + collectible event badge.

The PFP template uses the supplied circular HH Goa 2026 artwork as the frame, with the user's uploaded photo composited into its center.

## 📁 Main File

`HH_Goa_2026_Theme_Updated.html`

This is a self-contained HTML application. The PFP artwork is embedded into the HTML, so the frame does not need to be loaded from a separate local image file.

## 🚀 Running Locally

No build system is required.

### Option 1 — Open directly

Double-click:

`HH_Goa_2026_Theme_Updated.html`

and open it in a modern browser.

### Option 2 — Use a local server

For the most reliable browser behavior, serve the folder through a small local HTTP server.

With Python:

```bash
python3 -m http.server 8000
```

Then open:

`http://localhost:8000/HH_Goa_2026_Theme_Updated.html`

## 🧑‍💻 How to Use

1. Open the HTML file.
2. Select **PFP Frame** or **Builder Pass**.
3. Upload a photo.
4. Drag the photo inside the preview to reposition it.
5. Adjust zoom if required.
6. For Builder Pass, enter:
   - Name
   - Stack / role
   - Builder title
   - Currently crafting
7. Review the generated graphic.
8. Select **Download** to save a PNG.
9. Select **Share** to use the supported sharing flow.

## 🖼️ Image Processing

The generator uses an HTML `<canvas>` element.

The uploaded photo is drawn into a calculated crop window so different image dimensions can be handled without requiring the user to crop the image beforehand.

For the PFP format, the photo is rendered beneath the HH Goa frame artwork. The frame artwork is then composited over the photo so the transparent circular center becomes the visible portrait area.

## 📱 HEIC Support

The application first attempts to decode the image directly through the browser.

If the browser cannot decode HEIC/HEIF, the app dynamically loads `heic2any` from cdnjs and attempts to convert the photo to JPEG in the browser.

Internet access may therefore be required for HEIC conversion when the browser does not have native HEIC support.

## 🖨️ Output

### PFP Frame

- 1080 × 1080 canvas
- Square output
- Designed for social/profile-picture use

### Builder Pass

- 1080 × 1620 canvas
- Vertical 2:3 event-card composition
- Designed for social sharing rather than physical printing

The final output is generated as a PNG using Canvas `toBlob()`.

## 𝕏 / Social Sharing

The app prepares a caption containing:

`#FrameInGoa`

On browsers supporting native file sharing, the generated PNG can be passed to the device's share sheet.

When direct file sharing is unavailable, the app:

1. Downloads the generated image.
2. Opens an X/Twitter intent URL.
3. Pre-fills the caption.
4. Asks the user to attach the downloaded image.

### Important limitation

An X intent URL cannot directly attach a locally generated image file. Therefore, the desktop fallback requires the user to attach the downloaded PNG manually.

## 🔒 Privacy

Normal image generation happens locally in the browser.

The application does not require:

- Login
- Signup
- User account
- Image upload to an application backend

The selected photo is processed in the browser and rendered onto the canvas.

## 🧩 Main Technologies

- HTML5
- CSS3
- JavaScript
- Canvas API
- FileReader API
- Web Share API
- Google Fonts
- `heic2any` via cdnjs for fallback HEIC conversion

No framework or bundler is required.

## 🗂️ Important JavaScript Areas

The HTML contains the following major sections:

### State

Maintains:

- Current format
- Uploaded image
- Pan position
- Zoom amount
- Drag state

### Upload Handling

Handles:

- File selection
- Drag and drop
- JPG/PNG/WebP loading
- HEIC/HEIF detection
- HEIC fallback conversion

### Photo Positioning

The preview supports pointer-based dragging and a zoom slider.

### Format A

`renderFormatA()`

Responsible for:

- 1080 × 1080 canvas
- Photo crop
- HH Goa circular PFP frame
- Frame compositing

### Format B

`renderFormatB()`

Responsible for:

- Tropical sunset background
- Hacker Goa House branding
- Portrait
- Nameplate
- Role
- Builder title
- Builder class
- Beach bag
- Currently crafting
- Builder ID
- Barcode
- `#FRAMEINGOA` footer

### Download

`downloadImage()`

Exports the canvas as PNG.

### Social Sharing

`shareToX()`

Handles native file sharing and the X/Twitter fallback flow.

## 🎯 Project Goal

The generator is designed around a one-pass experience:

**Upload → Customize → Generate → Download / Share**

The goal is to make an HH Goa 2026 graphic feel like a collectible identity card rather than a generic profile-picture overlay.

## 🛠️ Customization

If you want to change the visual identity, the primary CSS variables are near the top of the `<style>` block.

Example:

```css
:root{
  --ink:#071518;
  --forest:#123c32;
  --cream:#fff4d9;
  --coral:#ff3d68;
  --orange:#ff8a24;
  --yellow:#ffd23f;
  --cyan:#28e7e0;
}
```

Changing these variables updates the main interface theme.

The generated artwork itself is embedded as image data for the PFP frame.

## ⚠️ Notes Before Deployment

For a public production deployment:

- Test HEIC conversion on current iOS Safari and Android browsers.
- Test the Web Share API on supported mobile browsers.
- Test the X fallback on desktop and mobile.
- Test large camera photos for memory/performance.
- Test the final generated PNG on multiple devices.
- If you need link-based sharing with an actual generated image preview, a server-side storage/share endpoint and dynamic OG-image route will be required. A purely local browser-generated image cannot by itself create a remotely accessible OG image URL.

## 📄 License / Assets

This project was created as an HH Goa 2026 event-generator concept using the supplied HH Goa visual direction and generated artwork.

If this is being submitted to an event or hackathon, confirm the organizer's rules for third-party fonts, external CDN dependencies, generated artwork, and branding before public deployment.

---

## Submission Checklist

- [ ] Open the HTML and test the PFP Frame.
- [ ] Test portrait and landscape photos.
- [ ] Test mobile upload.
- [ ] Test drag and zoom.
- [ ] Test Builder Pass fields.
- [ ] Test PNG download.
- [ ] Test native Share where available.
- [ ] Test X fallback.
- [ ] Verify `#FrameInGoa` appears in the share caption.
- [ ] Deploy the HTML to a public HTTPS URL.
- [ ] Open the public URL on a phone before submission.
- [ ] Submit the live link through the HH Goa submission form.

