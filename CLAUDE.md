# CLAUDE.md

Read this before changing anything in this repo. It is shared context for every Claude session that works on José's site (Claude Code and Claude Duet).

## What this site is

- Personal website of José Coronado, published with GitHub Pages from `main` at https://jfcoronado.github.io
- Plain static HTML and CSS. No build step, no framework, no JavaScript libraries.
- `index.html` is the English main page. `es/index.html` is the Spanish copy, reached from the ES / EN pill in the nav.
- `assets/` holds `style.css` and `headshot.jpg`.
- Look: dark palette only, Omarchy-style retro terminal feel (monospace headings, typed `whoami` prompt, pixel grid, stepped hover). All animation is CSS only and must stop under `prefers-reduced-motion`.

## How to work here

- Make every change in BOTH `index.html` and `es/index.html`, with the Spanish text translated, not copied. In the Spanish page, asset paths start with `../`.
- Keep the existing inline-style pattern: sections use `class="rv"`, cards use `class="card"` with `var(--card)` and `var(--line)`.
- When you replace an asset under the same name, bump its cache-busting query (`?v=2` to `?v=3` and so on) on both pages.
- Commit straight to `main` (Pages deploys from it). After pushing, check the live pages with a web fetch. Add a query like `?v=<commit>` to the URL to avoid a cached copy.
- Talk to José in Spanish. The site itself stays in English, with the Spanish copy under `es/`.

## Content rules José set

- Call him José, with the accent.
- CKS is one of the five Kubestronaut certifications. Never show it as a separate chip or badge outside Kubestronaut. In Certifications it stays in the Kubernetes group with the others.
- Certifications come from his Credly profile (https://www.credly.com/users/jose_coronado), in three groups: Kubernetes, Cloud, Other. Leave out courses and recognitions.
- Talks lists only talks he has already given. Right now that is only AMALIAConf 2026. Never add proposals or pending talks.
- No mentions of teaching (he did not teach in 2026) and no "starting to contribute" or "first steps upstream" phrasing.
- Community holds three cards: Cloud Native Panama (CNCF page, LinkedIn, Instagram, Linktree), ia² Latam (LinkedIn) and the CAPATEC Artificial Intelligence Commission (https://www.capatec.org.pa).
- Hero prompt reads `jfcoronado@area51:~$ whoami`.
- Hero second sentence: "Today I focus on Cloud strategy, Cloud Native and AI." / "Hoy me enfoco en estrategia Cloud, Cloud Native e IA."
- Profile photo is RC3_1602, cropped square, saved as `assets/headshot.jpg`.
- The banner under the hero is the animated pixel-art Panama City skyline seen from the Cinta Costera (inline SVG with its own `<style>`).
- Side projects shows four cards: etcd (featured), Contacts from business cards, Bicipasieros and Fitness dashboard. Home lab was removed and Dungeon Master is not shown.
- Side projects link only to public GitHub repos that are worth showing. Confirm a repo is public before linking it. Which projects to show is José's call.
- Project links: etcd → his PRs in etcd-io/website; Contacts → `contactos-tarjetas` + the live app; Bicipasieros → `bicipasieros-web` + `bicipasieros-sync`; Fitness → `fitness-dashboard-public`.
- Bicipasieros and Fitness link to clean public copies with fresh history. The originals (`strava-app`, `bicipasieros-function`, `fitness-dashboard`) stay private because their history holds credentials or personal data. Never link or publish the originals.
- Every card needs a link. Home lab was removed because it had none.
- Dungeon Master is a fork, not his. Never feature it.
- Before any repo goes public, scan its full history for secrets (API keys, Azure/Strava/Anthropic credentials) and personal data (weight, body data, server hostnames). If anything turns up, publish a fresh-history copy in a new repo instead of flipping the original.
- Keep his etcd contributions low-key: no numbers, no bragging.
- Only name other people on the site when José asks for it.

## Changelog / decisions

- 2026-12-14: Site went live. Added Certifications from Credly. Removed the separate CKS chip. Talks reduced to AMALIAConf 2026. Community renamed and reduced to Cloud Native Panama, then ia² Latam and CAPATEC added. Teaching and "first steps upstream" text removed. Hero prompt changed to `jfcoronado@area51`. New profile photo (RC3_1602). Hero focus sentence rewritten. Plain banner replaced by the animated pixel-art skyline.
- 2026-12-14 (Claude Code project, PRs 1 and 2): Side projects now feature etcd, with GitHub links for Contacts, Bicipasieros and Fitness; Home lab card removed; Dungeon Master left out. Bicipasieros and Fitness link to clean public copies (`bicipasieros-web`, `bicipasieros-sync`, `fitness-dashboard-public`) made after a secret scan.
- 2026-12-15: Added this CLAUDE.md so the Claude Code project and the Claude Duet channel share the same context.
