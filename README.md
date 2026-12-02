# Andrés Ariza

Systems engineer from Zipaquirá, Colombia. I build fast, custom websites for small businesses at [Aures Software](https://www.auressoftware.com), the studio I founded with designer Sara Cárdenas.

*En español: ingeniero de sistemas en Zipaquirá. Hago páginas web a la medida para negocios pequeños en [Aures Software](https://www.auressoftware.com).*

## What I'm working on

**[auressoftware.com](https://www.auressoftware.com)**, the studio's own site, in Spanish and English. It's the project I measure everything else against:

- Next.js and TypeScript, content in Keystatic, deployed on Vercel
- 52 industry pages (barbershops, dental clinics, law firms…), each written for how that business actually gets clients
- A contact flow that starts from the visitor's industry and sends both sides a clear email
- PageSpeed on mobile, measured on December 1, 2026: 96 performance, 100 accessibility, 100 best practices, 100 SEO
- A route checker that tests 100 URLs (status, canonical, hreflang, robots) before every release

The code is private because it's a client-facing business, but I'm happy to walk anyone through it.

## Open source

Two tools that came out of building that site, cleaned up so anyone can use them:

- **[ship-check](https://github.com/AndresAriza27/ship-check)** checks a website before you release it: status codes, canonical, hreflang return tags, robots, sitemap, axe and screenshots. One command or a GitHub Action
- **[human-writing-lint](https://github.com/AndresAriza27/human-writing-lint)** flags text that reads as machine-written, in Spanish and English: dashes, `not just X, but Y`, empty marketing verbs. It points at the exact line

## How I work with AI

I use AI assistants every day, and I treat their output the way I'd treat a new teammate's pull request.

1. **Spec first.** Every page has a written document (structure, copy rules, sizes, edge cases) before anyone writes code. The assistant works from that document, not from a vague prompt.
2. **Small patches.** Changes come in as small `git apply` patches with a clear scope, never as "rewrite the site".
3. **I verify, not the model.** Each patch has to pass type checking, lint with zero warnings, a production build, the route checker, an accessibility scan with axe and screenshots at 360, 1440 and 1905 px. If it doesn't pass, it doesn't ship.
4. **Human writing.** We keep a list of patterns that make text sound machine-written (em dashes, "not X, but Y", empty verbs) and every page is checked against it with [human-writing-lint](https://github.com/AndresAriza27/human-writing-lint).

The result is that AI speeds up the boring parts and I keep ownership of the decisions.

## Stack

I pick the tool for the business, not the other way around: custom code when speed and control matter, WordPress when the owner wants to edit everything themselves.

- **Code:** TypeScript, JavaScript, React, Next.js, Node.js, C#, SQL, CSS
- **WordPress:** WordPress and Elementor sites that the owner can edit on their own
- **Tooling:** Git, Playwright, Vercel, Resend, Google Search Console, Google Analytics

## Contact

- Website: [auressoftware.com](https://www.auressoftware.com)
- LinkedIn: [in/andres-ariza27](https://www.linkedin.com/in/andres-ariza27)
- Email: hola@auressoftware.com
