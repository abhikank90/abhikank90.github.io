# abhikank90.github.io

My personal site. It is plain HTML and CSS with no build step, so GitHub Pages serves it as it is.

- `index.html` has all the content.
- `style.css` has the styles.
- `assets/` holds the background engraving (Gustave Doré, The Empyrean, 1867, public domain, recoloured) and is for images. A profile photo goes here as `assets/photo.jpg`; the comment above the photo placeholder in `index.html` shows the line to swap in.

To publish, the repository has to be named `abhikank90.github.io`, with Pages set to deploy from the `main` branch, root folder.

To use a custom domain later, add a file named `CNAME` at the root with just the domain in it (for example `example.com`), set the domain under Settings > Pages, and point the domain's DNS at GitHub Pages.

The Email me buttons open a small contact box. It sends through Formspree (the form's `action` in `index.html`), which forwards messages to a private inbox, so no address appears on the page. To use another service, change that `action` URL.
