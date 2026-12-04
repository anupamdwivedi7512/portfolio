# Anupam Dwivedi — Portfolio

Static site (HTML + CSS + JavaScript). GSAP + ScrollTrigger and Lenis handle animation and smooth scrolling; Three.js draws the hero dome.

## Run
Serve the folder over HTTP so the 3D dome can read the images:
- VS Code: right-click `index.html` -> Open with Live Server, or
- Terminal: `npx serve .` or `python3 -m http.server 8000`, then open the address shown.
Opening `index.html` straight from disk works, but the dome tiles then show labelled placeholders instead of artwork.

## Edit content
Everything is in the `CONFIG` object at the top of `js/main.js`. Set `image: "assets/images/your-file.jpg"` on any item. Add LinkedIn, Figma links and a resume there (`social-links`, project records).

## Contact form
Set `contact-form.endpoint` (for example a Formspree URL) to post the form. Without it, the form opens the visitor's email app addressed to the configured email.

## Deploy
Upload the folder to Netlify, Vercel, GitHub Pages or any static host.
