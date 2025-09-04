# Leafy – Tuinman Website (Structuur en Keuzes)
Bij Leafy vind je alles voor een groene, verzorgde tuin: planten, bloemen, gereedschap en accessoires. Met kwaliteit, scherpe prijzen en snelle levering maken wij tuinieren makkelijk én leuk. Ontdek hoe jouw tuin kan bloeien en groeien!

## Doel
Alleen de projectstructuur en technische keuzes neerzetten voor een JavaScript-gedreven website voor een tuinman, inclusief keuze van framework en een database die eveneens volledig in JavaScript werkt.

## Gekozen framework: Next.js (JavaScript)
- SEO-vriendelijk: server-side rendering (SSR) en static site generation (SSG) out-of-the-box.
- Performance: image optimization, routing en bundling standaard geregeld.
- Productiviteit: duidelijke conventies (`app` router), snelle iteratie, rijk ecosysteem.
- Toekomstvast: brede community, veel documentatie en integraties.

Alternatieven als React (zonder Next), Vue/Nuxt of Svelte/SvelteKit zijn ook mogelijk, maar Next.js biedt de beste balans tussen snelheid, SEO en eenvoud voor dit type site.

## Gekozen database: LokiJS (JavaScript-only)
- 100% JavaScript: draait in Node en kan data naar een JSON-bestand wegschrijven.
- Snel voor MVP: in-memory met persist voor simpele data (bijv. contactaanvragen, services, testimonials).
- Eenvoudig te verplaatsen: geen extra server of Docker nodig in deze fase.

Let op: Voor productie met hogere betrouwbaarheid/schaalbaarheid kan later een volwaardige database (bijv. PostgreSQL, MongoDB) worden ingezet. LokiJS is ideaal voor de eerste iteratie en prototyping.

## Structuur
```
.
├─ app/
│  ├─ layout.js
│  ├─ page.js
│  └─ api/
│     └─ contact/
│        └─ route.js
├─ components/
│  ├─ Footer.jsx
│  └─ Header.jsx
├─ config/
│  └─ site.js
├─ lib/
│  └─ db/
│     └─ loki/
│        ├─ index.js
│        └─ seeds.js
├─ public/
│  └─ images/
│     └─ .gitkeep
├─ .env.example
└─ README.md
```

## Korte uitleg per map
- `app/`: Next.js app-router broncode. `page.js` is de homepagina; `layout.js` bevat de basislayout. API route voor formulierverwerking staat onder `app/api/contact/route.js`.
- `components/`: Herbruikbare UI-componenten zoals `Header` en `Footer`.
- `config/`: Sitebrede configuratie (bijv. sitenaam, navigatie).
- `lib/db/loki/`: LokiJS-initialisatie (`index.js`) en voorbeeld seeddata (`seeds.js`).
- `public/`: Statische assets (afbeeldingen, favicons, etc.).
- `.env.example`: Voorbeeld van benodigde omgevingsvariabelen.

## Startpunten (later in te vullen)
- Installatie van Next.js en LokiJS (npm) en scripts.
- Implementatie van formulierverwerking in `app/api/contact/route.js` die data in LokiJS opslaat.
- Styling en theming (bijv. Tailwind of CSS Modules) indien gewenst.

Deze repo bevat nu uitsluitend de structuur en placeholders, zodat we stap voor stap kunnen uitbouwen.
