# Kaleva Travels Official Website Preview

Clean static website preview for Kaleva Travels, a travel / Umrah / hotel booking company. The site is designed to build trust, present services clearly and drive booking inquiries through WhatsApp.

## Features

- Mobile-first responsive design
- Premium Islamic travel visual style
- Home, About, Packages, Hotels, Gallery and Contact pages
- WhatsApp-first booking buttons throughout
- Contact form that opens a pre-filled WhatsApp message
- SEO meta titles, descriptions and Open Graph tags
- Local assets organized in `assets/images/`, `assets/videos/` and `assets/icons/`
- GitHub Pages and Netlify ready

## Pages Included

- `index.html` - Home
- `about.html` - About
- `packages.html` - Umrah Packages
- `hotels.html` - Makkah & Madinah Hotels
- `gallery.html` - Gallery
- `contact.html` - Contact / Book Now

## Folder Structure

```text
/
├── index.html
├── about.html
├── packages.html
├── hotels.html
├── gallery.html
├── contact.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── assets/
│   ├── images/
│   ├── videos/
│   └── icons/
├── README.md
├── AGENTS.md
├── robots.txt
└── sitemap.xml
```

## How To Run Locally

Open `index.html` in a browser, or serve the folder with any static server.

Example:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## How To Deploy

### GitHub Pages

1. Push this folder to a GitHub repository.
2. Open repository Settings.
3. Go to Pages.
4. Choose the main branch and root folder.
5. Save and wait for GitHub to publish the site.

### Netlify

1. Drag and drop the project folder into Netlify Drop, or connect the GitHub repository.
2. Use the project root as the publish directory.
3. No build command is required.

## How To Replace Images / Videos

- Replace placeholder images inside `assets/images/`.
- Keep file names the same if you do not want to edit HTML paths.
- Add approved client videos to `assets/videos/`.
- Update `gallery.html` if videos need to be embedded.
- Use only public, licensed or client-provided assets.

## How To Update WhatsApp Number

Current placeholder number:

```text
+91 96321 14990
https://wa.me/919632114990
```

Update the number in:

- All `.html` files
- `js/script.js`

## SEO Notes

- Each page includes a unique title and meta description.
- `robots.txt` allows search engines to crawl the preview.
- `sitemap.xml` should be updated with the final live domain before publishing.
- Replace Open Graph image and content with approved final brand assets.

## Asset Credits / Placeholder Notice

Instagram assets could not be accessed from this environment. This preview uses generated and local placeholder visuals. Replace all placeholder imagery with verified client-approved assets before launch.

## Important Note

All business details, license numbers, images, hotel names, package details, pricing, policies and contact information must be verified by the client before publishing.
