# CAM-001 · Search and social metadata

## Restriction
Neumi's compliance sheet: "You cannot SEO a website that sells Neumi products other than your own
neumi.com website." Until Neumi says otherwise, every CAM-001 page hosted by LS3 carries:

```html
<meta name="robots" content="noindex, nofollow">
```
No keyword targeting, link building or search submissions for CAM-001 pages.

## Social-share metadata (allowed: controls how a shared link looks, not search ranking)
```html
<meta property="og:title" content="[approved page title]">
<meta property="og:description" content="[approved one-line description, no product claims beyond Neumi-approved wording]">
<meta property="og:type" content="website">
<meta property="og:url" content="https://lls3llc.github.io/landers/neuagehealth/[page].html">
```
Title ≤ 60 characters, description ≤ 155 characters. Fill only after gate G5.

## LS3's own properties
The LS3 publisher portfolio (`/partners/`) is indexable: it sells no Neumi products and does not
name them.
