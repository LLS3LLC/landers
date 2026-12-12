# CAM-001 · Attribution and tracking

## Identifiers
| Item | Value |
| --- | --- |
| Campaign ID | CAM-001 |
| `utm_campaign` | `cam-001` |
| Destination | https://neuagehealth.com (UTM parameters verified not to break it, 2026-12-11) |

## UTM scheme
`https://neuagehealth.com/?utm_source=<source>&utm_medium=<medium>&utm_campaign=cam-001&utm_content=<placement>`

| Placement type | utm_source | utm_medium | utm_content example |
| --- | --- | --- | --- |
| LS3 landing page button | `ls3` | `lander` | `benefit-hero` |
| QR code (print) | `ls3` | `qr` | `flyer-v1` |
| Social profile link | `instagram` / `tiktok` / `facebook` | `social` | `bio` |
| Paid social ad | `facebook` | `paid-social` | `routine-ad-1` |
| Native ad | `taboola` / `outbrain` | `native` | `explainer-1` |
| Email | `email` | `email` | `newsletter-2027-01` |

## Measurement: what's possible today, at no cost
- **Sales and enrolments:** recorded in the Neumi back office (the source of truth). The store
  is Neumi's platform; LS3 cannot install tracking on it. Whether the back office reports UTM
  sources is unconfirmed: check the Neumi back office reports.
- **Clicks on LS3 pages:** GitHub Pages has no built-in analytics. Free options to decide on
  later (none installed, none paid): ad-platform click reporting, and the platform pixels that
  ad networks provide (installing one requires updating the privacy policy).
- **QR scans:** counted as visits carrying `utm_medium=qr` wherever the destination reports UTMs.

## QR registry
| File | Encodes | Status |
| --- | --- | --- |
| `qr/cam-001-flyer-v1.svg` | `https://neuagehealth.com/?utm_source=ls3&utm_medium=qr&utm_campaign=cam-001&utm_content=flyer-v1` | **Not for distribution** until Neumi approves the printed piece (gate G5) |
