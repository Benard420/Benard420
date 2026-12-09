# PointEdge Properties: trust first real estate in Abuja

**Client:** PointEdge Properties, Area 8, Abuja  
**Live:** [pointedgeproperties.com](https://pointedgeproperties.com)  
**Role:** Product design, art direction, design system, Figma, front end, back end, launch  
**Timeline:** November to December 2026

## The brief

Buying land or a home in Abuja runs on trust. Buyers, and especially Nigerians abroad, worry about fake titles and money paid to the wrong person. PointEdge needed a site that shows title checked properties, makes booking an inspection easy, and says clearly that payment only goes into the company account.

## The process

I designed ten visual directions, narrowed them with the client to two, and took **Direction A (Skyline)** to launch. Nothing was allowed to resemble the sister brand I built alongside it: different fonts (Manrope and DM Mono), icons (Lucide), palette and navigation.

## What I built

- **15 pages:** home, about, properties, the Trinity Eden estate, facility management, a diaspora buyer guide, book a visit, contact, FAQs, guides and articles, a property page, privacy, a designed 404 and an offline page.
- **A floating dock** for navigation with a "Book a visit" call to action that never leaves the screen, shortening to an icon on small phones.
- **Inspection booking** with a custom date picker and dropdowns, and a WhatsApp option with a prefilled message.
- **A form success moment** where a key turns and nails rain onto the card.
- **Light and dark mode,** each with its own silver glass and lime details.
- **A button system:** three sizes (44, 54, 66px), fixed padding and gaps, only the width grows with the label.
- **Sanity CMS** set up for listings and guides.

## Engineering

- Static pages from a Node build, served from Cloudflare's edge, with GSAP, Lenis and Three.js loaded only where they are used.
- Self hosted fonts and responsive WebP images in an 800px step for phones.
- Content security policy with hashed scripts and no outside scripts at all, HSTS and the full set of security headers.
- Form handler on a Cloudflare Function with a bot trap, Turnstile support and escaped, length capped fields.
- Service worker and offline page.

## Results

| Measure | Score |
| --- | --- |
| Google PageSpeed, phone | 96 performance, 100 accessibility, 100 best practice, 100 SEO |
| Largest content shows (phone) | 2.1 s |
| Automated accessibility errors (axe, every page, phone and desktop) | 0 |
| Known vulnerable packages | 0 |
| Structured data | RealEstateAgent, WebPage, Article, FAQPage, Breadcrumbs |

## In Figma

60 editable screens (15 pages at 1440, 1280, 820 and 390), rebuilt from the live code with auto layout and bound to the theme variables. Header, dock, footer and the button system are components used across every screen.
