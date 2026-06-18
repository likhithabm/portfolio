<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://ai.google.dev/static/site-assets/images/share-ais-513315318.png" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/400c4b47-fa56-4c32-b9d7-382db52b7b05

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`

---

## How to Customize and Replace Images

Every image, screenshot, logo, and decoration in this portfolio has been organized into central folders under the `public/images/` directory.

To replace any image, simply copy/save your new image file into the corresponding folder with the **same filename**. If your new image uses a different extension (for example, `.png` instead of `.svg`), you can update the mapping in the centralized images config file at [src/constants/images.js](file:///c:/Users/Likhitha BM/Desktop/portfolio_1 zip.tsx/src/constants/images.js) and inside the `<script>` tag in [index.html](file:///c:/Users/Likhitha BM/Desktop/portfolio_1 zip.tsx/index.html).

### Organized Folder Structure

```
public/images/
├── profile/
│   ├── profile-photo.svg     <- Main hero profile photo (Grayscale illustration default)
│   └── avatar.svg            <- Small round avatar for the scrolling marquee band
│
├── projects/
│   ├── project-lstm.svg      <- Stock Market LSTM predictor screenshot
│   ├── project-medisimple.svg <- Medi-Simplify AI Health platform screenshot
│   ├── project-dashboard.svg  <- Data Analytics Dashboard screenshot
│   └── project-ibm.svg        <- IBM Data Fundamentals screenshot
│
├── certificates/
│   ├── ibm-cert.svg          <- IBM Data Fundamentals Professional Certificate
│   └── certificate-1.svg     <- General certificate placeholder
│
├── internships/
│   └── internship-1.svg      <- Internship experience photo
│
├── education/
│   ├── svit-logo.svg         <- Sai Vidya Institute of Technology Logo
│   ├── svit-campus.svg       <- SVIT campus / facilities photo
│   ├── svit-dept.svg         <- SVIT department logo / mark
│   ├── nagarjuna-logo.svg    <- Nagarjuna Pre-University Logo
│   ├── nagarjuna-building.svg <- Nagarjuna campus / building photo
│   └── nagarjuna-grad.svg    <- PCMC stream graduation / student photo
│
├── achievements/
│   ├── hackathon-logo.svg    <- SVIT Hackathon event logo
│   ├── hackathon-team.svg    <- Hackathon team group photo
│   ├── hackathon-award.svg   <- Award ceremony or trophy photo
│   ├── lstm-thumb1.svg       <- LSTM chart / loss curve screenshot
│   ├── lstm-thumb2.svg       <- LSTM recurrent network block diagram
│   └── lstm-thumb3.svg       <- LSTM social preview screenshot
│
├── gallery/                  <- Folder for additional portfolio / gallery photos
├── skills/                   <- SVG icons for tech stack (Python, React, etc.)
├── logos/                    <- Extra branding or corporate logo files
└── backgrounds/
    ├── felt.png              <- Felt paper texture overlay (covers the whole site)
    ├── cityscape.svg         <- City silhouette in the contact section
    ├── parallax-waves.svg    <- Parallax wave graphics
    ├── why-hire-1.svg        <- Graphic for "Research-Driven" card
    ├── why-hire-2.svg        <- Graphic for "Full-Stack AI" card
    ├── why-hire-3.svg        <- Graphic for "Fast Learner" card
    └── why-hire-4.svg        <- Graphic for "Team Player" card
```

### Supported Formats
You can use any of the following standard web image formats:
* **PNG** (Recommended for screenshots, icons, and logos with transparent backgrounds)
* **JPG / JPEG** (Recommended for photos, certificates, and buildings)
* **WEBP** (Recommended for optimized loading performance)
* **SVG** (Recommended for vector illustrations, logos, and simple clean graphics)

### Recommended Image Dimensions & Sizes

| Section | Target File(s) | Recommended Size | Aspect Ratio | Tips |
| :--- | :--- | :--- | :--- | :--- |
| **Hero Profile Photo** | `profile/profile-photo.*` | `480px x 640px` | `3:4` | High contrast portrait works best |
| **Marquee Avatar** | `profile/avatar.*` | `120px x 120px` | `1:1 (Square)` | Centered face, circular crop |
| **Project Screenshot** | `projects/project-*.*` | `800px x 500px` | `16:10` or `16:9` | Dashboard or home screen mockup |
| **Certificates** | `certificates/*.*` | `1000px x 700px` | `4:3` or `16:11` | Scanned document format |
| **Timeline Thumbs** | `achievements/*`, `education/*` | `300px x 300px` | `1:1 (Square)` | Small cropped badge or logo |
| **Skill Icons** | `skills/*.*` | `48px x 48px` | `1:1 (Square)` | Flat SVGs work best with brutalism |
| **Background Texture**| `backgrounds/felt.png` | `100px x 100px` | `1:1 (Seamless)` | Seamless small repeating pattern |
| **Contact Cityscape**| `backgrounds/cityscape.*` | `400px x 460px` | `20:23` | High-contrast drawing/photo |

