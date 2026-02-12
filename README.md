<div align="center">
  <img src="assets/logo.png" alt="Rabet Logo" width="120" />
</div>

# Rabet App Download Page

This project is the landing page for downloading the **Rabet** Android application. It features a modern, responsive design with "glassmorphism" aesthetics, bilingual support (English & Arabic), and advanced SEO optimization.

## Features

- **Modern UI/UX**: Dark theme, gradient texts, floating animations, and glass-effect cards.
- **Bilingual**: Full support for English (`index.html`) and Arabic (`index-ar.html`) with RTL layout.
- **Responsive**: Optimized for desktops, tablets, and mobile devices.
- **Platform Options**:
  - **Android**: Direct APK download button.
  - **iOS/Web**: Modal popup directing users to the web application (`rabet-platform.vercel.app`).
- **SEO Optimized**:
  - Meta tags for keywords, description, and author.
  - Open Graph (Facebook/LinkedIn) and Twitter Card tags.
  - `robots.txt` and `sitemap.xml` for search engine indexing.
  - JSON-LD Structured Data (`SoftwareApplication` schema).
  - Canonical and Hreflang tags for international SEO.

## Directory Structure

```
app_download/
├── assets/             # Images and APK file
│   ├── logo.png
│   └── Rabet.apk
├── css/
│   └── style.css       # Main stylesheet (includes RTL support)
├── index.html          # English landing page
├── index-ar.html       # Arabic landing page
├── robots.txt          # Crawler instructions
└── sitemap.xml         # Site structure for Google Search Console
```

## How to Deploy

This project is static HTML/CSS and can be deployed anywhere (Vercel, Netlify, GitHub Pages, or any shared hosting).

### Vercel (Recommended)

1.  Push this folder to a GitHub repository.
2.  Import the repo into Vercel.
3.  Vercel will automatically detect the static files and deploy them.

## Editing

- **Text**: Edit `index.html` (English) and `index-ar.html` (Arabic).
- **Styles**: Edit `css/style.css`.
- **SEO**: Update meta tags in the `<head>` section of both HTML files.

## SEO Note

Refer to `seo_guide.md` (if available in artifacts) or the `sitemap.xml` for details on how to get indexed by Google.
