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

## How I work with AI

I use AI assistants every day, and I treat their output the way I'd treat a new teammate's pull request.

1. **Spec first.** Every page has a written document (structure, copy rules, sizes, edge cases) before anyone writes code. The assistant works from that document, not from a vague prompt.
2. **Small patches.** Changes come in as small `git apply` patches with a clear scope, never as "rewrite the site".
3. **I verify, not the model.** Each patch has to pass type checking, lint with zero warnings, a production build, the route checker, an accessibility scan with axe and screenshots at 360, 1440 and 1905 px. If it doesn't pass, it doesn't ship.
4. **Human writing.** We keep a list of patterns that make text sound machine-written (em dashes, "not X, but Y", empty verbs) and every page is checked against it.

The result is that AI speeds up the boring parts and I keep ownership of the decisions.

## Stack

TypeScript, JavaScript, React, Next.js, Node.js, C#, SQL, CSS, Playwright, Git. Comfortable with Vercel, Resend, Google Search Console and Analytics.

## Earlier projects

Before Aures I built smaller React projects while learning: a [to-do app](https://github.com/AndresAriza27/TodoList-React), a [shopping cart](https://github.com/AndresAriza27/ShoppingCart) with API consumption and a few portfolio sites. They're kept here as a record of where I started.

## Contact

- Website: [auressoftware.com](https://www.auressoftware.com)
- LinkedIn: [in/andres-ariza27](https://www.linkedin.com/in/andres-ariza27)
- Email: hola@auressoftware.com
