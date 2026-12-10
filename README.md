# Sandra Benard

**Product designer moving into AI engineering. Lagos, Nigeria.**

I design products and ship real client websites by working side by side with AI coding agents. I am learning to code properly as I go, and I am open about that: I direct the agents, set the standards, review every change and decide what goes live. Each project teaches me more of the code underneath, and the commits here are where that learning shows.

I run [Sandra Benard Studio](https://www.sandrabenard.com/), taking small businesses from first meeting to a fast, secure, accessible site.

### What I am building toward

AI engineering, with a designer's eye for the human side: agent workflows that produce work you can trust, quality gates that catch what an AI misses, and interfaces people actually enjoy using.

### How I work with AI agents

- **A studio playbook the agents follow.** One thread per stage (invoice, build, finance), live checklists, project memory, and written rules the agents must respect, such as never touching passwords and asking before anything that cannot be undone.
- **Standards as code, not vibes.** Every pull request runs a CI gate: build, unit tests, accessibility (Playwright + axe, zero violations), page weight budget, broken links and SEO keyword checks. If it fails, it does not merge.
- **Human approval on what matters.** Agents open the pull requests; I review and approve the merge.
- **Design and code stay in sync.** Figma screens are rebuilt from the live code as editable, auto layout frames bound to the design system.
- **I turn lessons into rules.** When something breaks once (a stale cache, a mismatched browser driver, a label screen readers misread), it becomes a written standard every new build starts from.

### Recent work

| Project | What we shipped | Live |
| --- | --- | --- |
| **Pharez Industries** · manufacturer, Abuja | 26 page brand site, design system, product catalogue, quote and careers forms, Sanity CMS | [pharezindustries.com](https://pharezindustries.com) · [case study](case-studies/pharez-industries.md) |
| **PointEdge Properties** · real estate, Abuja | Full redesign, listings, inspection booking, diaspora buyer journey, Sanity CMS | [pointedgeproperties.com](https://pointedgeproperties.com) · [case study](case-studies/pointedge-properties.md) |

Client code stays private. The case studies cover the thinking, the build and the results.

### The bar every site has to clear

- Phone PageSpeed 96+, heaviest phone first view about half a megabyte, films cut smaller for phones.
- Zero automated accessibility errors, checked on every pull request.
- Strict content security policy with hashed scripts, HSTS, rate limited and tested form endpoints.
- A designed 404, an offline page that works without signal, and a share card.

### What I am learning right now

JavaScript and Node fundamentals, reading and testing the code agents write, Playwright, Cloudflare Workers, and building with the Claude API.

### Toolkit

`Claude Code` `Figma` `HTML / CSS / JavaScript` `Node` `node:test` `Playwright + axe` `GitHub Actions` `Cloudflare Pages + Workers` `Sanity` `GSAP` `Three.js`

### Say hello

Projects, collaboration or AI engineering roles: [sandrabenard.com](https://www.sandrabenard.com/)
