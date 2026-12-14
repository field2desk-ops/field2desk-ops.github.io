# Field2Desk website refresh

This is a simplified, responsive redesign of the Field2Desk landing page, prepared for GitHub Pages.

## Files

- `index.html` — complete single-page website.
- `assets/field2desk-wordmark.webp` — cropped wordmark from the supplied logo.
- `assets/field2desk-icon.webp` — cropped emblem from the supplied logo, used as the favicon.
- `assets/field2desk-social.jpg` — social-sharing preview based on the supplied logo.
- `assets/field2desk-logo-original.webp` — original logo image supplied for this refresh.

## Publish to GitHub Pages

1. Download and extract this folder.
2. Upload `index.html` and the `assets` folder to the root of the repository that publishes `https://field2desk-ops.github.io/`.
3. Keep the `assets` folder name and file names unchanged.
4. Commit and push the changes. GitHub Pages will publish the updated page.

## Before publishing

- **Contact email:** The current HTML keeps `noblezamaribelle@gmail.com`, which was present in the previous website code. Replace it with a business inbox if preferred.
- **Calendly:** The page currently uses `https://calendly.com/noblezamaribelle/30min`, retained from the previous code.
- **Inquiry form:** Because this is a static GitHub Pages site and the previous code had a placeholder Formspree ID, the form currently prepares an email draft. To receive submissions directly through the page, create a Formspree form (or another form endpoint) and set `FORM_ENDPOINT` near the bottom of `index.html` to the real endpoint URL.
- **Claims and proof:** No testimonials, client metrics, or case-study results were invented. Add real, permission-approved proof when it is available.
- **Privacy and terms:** The old page linked to `privacy.html` and `terms.html`, but those files were not included. The new version removes those broken links. Add reviewed policy pages before collecting personal information through a connected form.

## Design direction

The redesign uses the supplied navy, teal, and white logo palette; a restrained type system; consistent cards and spacing; and fewer decorative animations. The main operational tools are retained, including trade tabs, the call-handling demo, the missed-call opportunity calculator, coverage models, FAQs, and contact options.
