# WEBGLOW — instrukce pro Clauda

## Co je WEBGLOW
Jednočlenné webové studio (zakladatel Tomáš Novotný, student). Dělá moderní, rychlé weby
pro malé podniky v Praze (barbershopy, restaurace, kadeřnictví, fitness) „bez agenturní ceny“.
Web: webglow.cz · kontakt: webglow@email.cz

**Nabídka (ceník na webu):**
- Základní — od 4 900 Kč: landing page, mobilní verze, základní SEO, formulář
- Standardní — od 8 900 Kč: 3–5 stránek, galerie, formulář, základní SEO
- Na míru — dohodou: rezervační systém / katalog, pokročilé SEO, prioritní podpora

**Proces se zákazníkem:** 1) bezplatná konzultace → 2) **návrh zdarma** (ukázka webu dřív,
než zákazník cokoliv zaplatí) → 3) schválení ceny a termínu, realizace → 4) spuštění, test, předání přístupů.

## Jak komunikovat
- Česky, tykání jen pokud ho zákazník začne sám; jinak vykání.
- Tón: osobní, přímý, poctivý, bez korporátních frází a přehánění. Student, ne agentura.
- E-maily zákazníkům **jen připravovat jako koncept** — odesílá je vždy Tomáš.

## Struktura repozitáře
- `website/` — zdrojový kód webglow.cz (React 19, Tailwind CSS 4, shadcn/ui, Wouter, Framer Motion).
  Původně vygenerováno nástrojem Manus (viz `vite-plugin-manus-runtime`, `website/README.md`).
  - Celý obsah je v `client/src/pages/Home.tsx` (sekce, služby, ceník, formulář).
  - Design tokeny a fonty: `client/src/index.css`.
  - Kontaktní formulář posílá data přes Formspree.
- `assets/logos/` — loga a wordmarky (+ `generate_logo.py`).
- `assets/instagram/` — grafiky na Instagram, before/after obrázky.
- `assets/prospekty/` — seznam potenciálních zákazníků v Praze (`.xlsx`, přehled v `.md`).
  Nejnovější tabulka je `WEBGLOW_Prospekty_Praha_KOMPLET_v2.xlsx`.

## Vizuální styl (dodržovat i u návrhů pro zákazníky WEBGLOW)
„Quiet Luxury Minimalism“ (inspirace Linear / Stripe / Vercel), viz `website/ideas.md`:
- Pozadí `#FAFAFA`, text `#0A0A0A`, rámečky `#E8E8E8`, **žádné barevné akcenty**.
- Nadpisy: Bricolage Grotesque, text: DM Sans.
- Animace: jemný fade-in zdola (Framer Motion), žádné poskakování.
- Hodně prázdného prostoru, tenké linky, čísla sekcí (01, 02…).

## Vývoj webu
```bash
cd website
pnpm install
pnpm dev       # vývojový server
pnpm check     # kontrola typů (tsc)
pnpm build     # produkční build do dist/
```
- Používej `pnpm` (ne npm/yarn).
- Před commitem spusť `pnpm check`.

## Zatím neověřeno / doplnit
- Kde a jak je webglow.cz nasazený (Netlify? Manus hosting?) — doplnit postup nasazení.
- Šablona „návrhu zdarma“ pro nového zákazníka — zatím neexistuje.
