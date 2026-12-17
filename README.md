# Sekiziyivu Enterprises website

Source of [www.sekiziyivugroup.com](https://www.sekiziyivugroup.com), the company site of Sekiziyivu Enterprises Inc., an AI-first software company building a field-operations and predictive intelligence platform for distributors, agent networks and mobile money businesses in East Africa.

## What is here

| File | Purpose |
| --- | --- |
| `index.html` | The whole site: one self-contained page with inline CSS and JavaScript |
| `_headers` | Security headers for Cloudflare Pages |
| `robots.txt` | Crawler rules, including AI search crawlers |
| `sitemap.xml` | Sitemap for search engines |

## Features

- Live sample dashboard drawn in SVG (route map, progress bars, AI alert)
- Four-step qualifying pop-up and a demo request form, both posting to FormSubmit with a `source` field so each lead shows where it came from
- WhatsApp fallback when a form cannot be sent
- Light and dark themes, responsive down to 360px, reduced-motion support
- Organization structured data (JSON-LD) for search engines

## Hosting

Deployed on Cloudflare Pages (project `sekiziyivu`). The custom domain www.sekiziyivugroup.com points to `sekiziyivu.pages.dev`; the bare domain forwards to www.

## Contact

derrick@sekiziyivugroup.com
