# SEO campaign history (moved out of CLAUDE.md, 19.11.2026)

- Done: Search Console (domain property sc-domain:niktos.com) has sitemap.xml; Bing Webmaster has sitemap + 14 URLs submitted; Google Business Profile exists + verified (links in `src/site.js`, cid 9343046975854003937).
- Google "Request indexing" done 15.10.2026 for `/`, `/preise/`, `/webdesign-ludwigsburg/`, `/seo-ludwigsburg/`, `/kontakt/` (all "Indeksiranje zatraženo"). Daily quota is small – further URLs (e.g. blog, leistungen) can follow on later days; the Chrome extension must be connected and the browser window wide (mobile layout shifts coordinates).
- SERP "webdesign ludwigsburg": map pack = ip2C (5.0, 40 reviews), klein.multimediadesign (14), Himbeerrot (15); organic also Ludwigsburg Werbung, Seven Bytes, Highscore, Hochkonzept, werbeagentur.de, Ranking Köche, Meinwerbung.de (Handwerker niche), Feedbax listicle (AI overview cites such lists). Ads: Ostend Digital, Hochkonzept.
- Our edge: **fixed prices** (competitors show none), transparent work. Gaps: 0 reviews, only one reference (Kabic), no directory/listicle presence, no backlinks, thin blog.
- **Update 10.11.2026:** audit done (`Web Stranice/Izvjestaji/Niktos/seo/2026-11-10_seo-audit.md` + GSC baseline JSONs: 28 days = 28 brand clicks, 0 non-brand clicks, 1 529 non-brand impressions at positions ~30–80; /blog/ ranks 17 for "seo ludwigsburg", /seo-ludwigsburg/ 47). Live since 10.11.: keyworded H1 on SEO + Leistungen, "Website erstellen lassen" in Webdesign intro, footer titles no longer H2, blog→Webdesign/SEO links, Dominate without Google profile + no "Nr. 1" claims, Google profile in LocalBusiness `sameAs`. Deploy works again (webhook + cron, ~5 min); `npm run deploy` refuses with uncommitted changes. The e-mail signature lives outside the repo since 13.11.2026 (`Web Stranice/Niktos/email-signature/`); its live icons are served from `src/static/assets/email/`.
- Tools: claude-seo v2.5.0 installed globally (config `~/.config/claude-seo/google-api.json`, GSC via service account, no PageSpeed key yet) and Nikola's own skill `/seo-launch` (`~/.claude/skills/seo-launch/SKILL.md`: launch / audit / monitor, site registry, rules filter). Needs a new session to load. Next measurement: monthly snapshot (`/seo-launch monitor`), compare non-brand clicks/positions for seo/webdesign ludwigsburg. Do not use `/seo google index`.
- Decisions: Google profile name = "Niktos" only (legal name "Niktos - Nikola Planinic", written without ć everywhere), address stays visible. All add-on prices on `/preise/` (extra page, blog article, languages, logo, Google profile setup) are "auf Anfrage" since 10.11.2026 (they were invisible white-on-white before; Nikola decided not to publish prices for extras). Google profile setup for clients: owner stays the client, Nikola as manager. Open: Google profile texts/reviews; directories (drafts ready, see update below).
- **Decisions 12.11.2026:** legal name = "Niktos - Nikola Planinic" (it is the full name of his Kleinunternehmen; `legalName` in `site.js`, Impressum, footer, mail templates updated). Care is always "ab 39 € / Monat" (never a fixed 39 €, schema uses AggregateOffer lowPrice); Check stays 49 €. SEO session 2 changes (titles, Launch step) deployed 12.11.2026.
- **Kabic has already written a Google review (10.11.2026)**; more reviews only from real clients, no incentives, no review gating.
- **Update 10.11.2026 (evening, SEO session 2):** `/seo-launch audit` run on live URL (report `Izvjestaji/Niktos/seo/2026-11-10_seo-audit-2.md`; skill works, claude-seo parse/fetch scripts + GSC sitemap/inspect OK). Fixed in source (commit `07ff8fc`, **not deployed yet unless noted below**): four titles ≤ 60 chars (home, kontakt, ueber-mich, blog article), `check-seo.js` title limit now 60, Launch process step no longer promises the Unternehmensprofil (it is an on-request service), `googlePlaceId` = `ChIJBf7e4WnRmUcR4caQE7krqYE` (derived from the Maps feature id, verified: the writereview link opens the Niktos profile). Request indexing sent via Search Console UI for `/seo-ludwigsburg/`, `/leistungen/`, `/webdesign-ludwigsburg/`, `/preise/`, `/blog/` (all "Indeksiranje zatraženo"; GSC sometimes shows a transient error on the first click, a second click works). Delivered drafts in `Izvjestaji/Niktos/seo/`: `2026-11-10_google-profil-texte.md` (profile texts, services, Q&A, first post, review-request messages), `2026-11-10_verzeichnisse-daten.md` (NAP + texts + per-directory notes; Das Örtliche/11880/werbeagentur.de conditions unverified, read before registering; Yelp: never ask for reviews), `2026-11-10_artikel-was-kostet-eine-website.md` (article draft, awaiting Nikola's OK, not in `src/`), `2026-11-10_content-plan.md` (articles, niches, towns; no doorway pages). Open: Nikola enters the profile texts himself and renames the profile to "Niktos";  next snapshot ~10.12.2026 (`/seo-launch monitor`).
- Plan: (1) Google profile text + review request message, get 5–10 honest reviews; (2) directory/listicle entries (Das Örtliche, Gelbe Seiten, 11880, Yelp, Apple Business Connect, Bing Places, Feedbax, werbeagentur.de) with identical NAP; (3) articles/landing pages on prices ("Was kostet eine Website"), niches (Handwerker, Friseur, Praxis) and neighbouring towns – real content only, no doorway pages. Nobody can guarantee #1; realistic 3–6 months.

- 23.11.2026 – Das Örtliche check: search "Niktos" in Ludwigsburg (https://www.dasoertliche.de/?kw=Niktos&ci=Ludwigsburg&form_name=search_nat) and without city = "keinen Treffer". Entry NOT live yet. Next: Nikola calls Verlag Karl Leitermeier, 0711 66780, about Auftrag 1581985; re-check afterwards.

## 23.11.2026 – Google naziv "Niktos" / Bing Places (provjera, read-only)
- Business Profile dashboard (business.google.com/locations): profil prikazan kao **"Niktos"**, status Potvrđeno, bez poruke o dokazu/pregledu.
- Javni Google Maps (cid 9343046975854003937): još uvijek **"Niktos - Webdesign Ludwigsburg"** (5,0 ★, 1 recenzija) – promjena još nije javno vidljiva (cache/odgoda).
- Bing Places "Sync with Google" NIJE započet: čekamo da Maps javno pokaže samo "Niktos". Ponoviti provjeru za 1–2 dana.

## 23.11.2026 – Bing Places kartica (javna provjera, read-only)
- bing.com/maps "Niktos Ludwigsburg" → samo grad Ludwigsburg; "Niktos Marbacher Str. 98 71642 Ludwigsburg" → samo adresna točka (48.903018, 9.208009), bez poslovne kartice. Bing web-pretraga "Niktos Webdesign Ludwigsburg": niktos.com stranice indeksirane, bez map-paketa/kartice.
- Zaključak: kartica NIJE javno vidljiva (1–10 dana nakon 13.11.). Ništa promijenjeno u Bing Places. Ponoviti ~25.–27.11.; usporedba NAP-a moguća tek kad se pojavi.

## 23.11.2026 – Bing indeks (URL Inspection, read-only)
- Sitemap https://niktos.com/sitemap.xml: Success, 15 URL-ova (zadnji crawl 21.11.). Indeksirano: `/`, `/webdesign-ludwigsburg/`, `/seo-ludwigsburg/`. "Discovered but not crawled": `/blog/`, `/website-check/`, `/blog/was-kostet-eine-website/` (poslani 13.11.). Ništa nije ponovno slano.

- 23.11.2026: philippritschel.de unos provjeren (read-only) - domena se i dalje NE razrješava (curl exit 6 "could not resolve host", browser navigacija neuspješna), stranica /niktos-webdesign-ludwigsburg-ludwigsburg/ nedostupna kao i 17.11. Adresa/telefon/web nisu provjereni. Prijedlog: nova provjera 4.12.2026. Vlasnik nije kontaktiran.

## 23.11.2026 – Gelbe Seiten provjera (read-only)
- gelbeseiten.de pretraga "Niktos" + Ludwigsburg: **0 Treffer** ("keine passenden Einträge" u cijeloj Njemačkoj); bundesweit samo nepovezani "Fliesen Nikos Chalatsis". "Webdesign" + Ludwigsburg: Niktos nije u rezultatima. Unos (Grundeintrag, potvrđen 13.11.) još NIJE vidljiv – redakcijska provjera traje. NAP/radno vrijeme nije bilo moguće provjeriti. Nikakve plaćene nadogradnje. Ponoviti provjeru ~30.11.2026 (ako ni tada, pogledati status u Gelbe Seiten/Verlag mailu ili nazvati podršku).

## 23.11.2026 – Slike, ImageObject, image sitemap, IndexNow
- Svaka slika u `src/images.config.js` (SEO ime, alt, caption). Ablauf ikone preimenovane u `webdesign-ablauf-N-<korak>.webp`. ImageObject s creator/creditText/copyrightNotice: Person.image (avatar), Referenzen CreativeWork.image (Kabic desktop + mobil, contentLocation Bietigheim-Bissingen), primaryImageOfPage s dimenzijama. Image sitemap sad sadrži sve sadržajne slike po stranici (bez avatara i ikona).
- Iskreno: EXIF GPS ne pomaže (Google ga ne koristi), ne dodavati. Najveći učinak slika = prave fotke (profi portret, više stvarnih projekata). Komlab i Spatzennest NIKAD kao reference.
- IndexNow: `npm run deploy` nakon pusha čeka da je deploy live i šalje promijenjene stranice na api.indexnow.org (Bing). Ključ je javan po dizajnu (`site.indexNowKey`).

## 24.11.2026 – Standortseiten live + indeksiranje
- Live: hub `/einsatzgebiet/` + 35 stranica `/webdesign-<ort>/` (detalji: `docs/standortseiten.md`). Footer: "Ludwigsburg & Umkreis · Region Stuttgart · deutschlandweit" → Umkreis vodi na hub.
- Sitemap ponovno poslan u GSC (sc-domain:niktos.com, puni URL https://niktos.com/sitemap.xml): 51 otkrivena stranica. IndexNow (Bing) poslan za 51 URL.
- GSC "Zatražite indeksiranje" (10 = dnevni limit) za: /einsatzgebiet/, stuttgart, kornwestheim, bietigheim-bissingen, freiberg-am-neckar, besigheim, korntal-muenchingen, asperg, waiblingen, remseck-am-neckar. Svi su bili "Otkriveno – trenutačno nije indeksirano".
- Još zatražiti (~10/dan), dan 2: marbach-am-neckar, ditzingen, vaihingen-an-der-enz, leonberg, fellbach, gerlingen, backnang, sachsenheim, stuttgart-zuffenhausen, stuttgart-feuerbach. Dan 3: stuttgart-weilimdorf, stuttgart-stammheim, tamm, moeglingen, markgroeningen, schwieberdingen, hemmingen, steinheim-an-der-murr, affalterbach, benningen-am-neckar. Dan 4: pleidelsheim, murr, erdmannhausen, ingersheim, boennigheim, kirchheim-am-neckar. (Nije obavezno – sitemap + interni linkovi ih ionako dovode; ručni zahtjev samo ubrzava.)
- 25.11.: zatraženo indeksiranje za ditzingen (potvrđeno "Indeksiranje zatraženo"). Preskočeno jer već na Googleu: marbach-am-neckar, vaihingen-an-der-enz. Leonberg: GSC javio "Kvota je premašena" → zahtjev nije poslan, run zaustavljen. Nisu zatraženi ni provjereni (nakon kvote): fellbach, gerlingen, backnang, sachsenheim, stuttgart-zuffenhausen, stuttgart-feuerbach. Jučerašnje provjere (bez novog zahtjeva): /webdesign-stuttgart/ i /einsatzgebiet/ su već indeksirani.
- Provjeriti indeksaciju i prve impresije za "webdesign <ort>" kod snapshota ~10.12.2026.

## 28.11.2026 – Indeksacija gotova + provjera imenika
- GSC URL Inspection API: **sve 35 Standortseiten + hub + sve glavne stranice su "Submitted and indexed"**. Ručni zahtjevi za gradove više nisu potrebni (dan 3/4 otpada).
- Ponovno indeksiranje zatraženo (stranice promijenjene nakon zadnjeg crawla): /blog/was-kostet-eine-website/ (crawl 13.11., novi title 24.11.), /webdesign-ludwigsburg/, /seo-ludwigsburg/, /leistungen/, /preise/ (crawl 10.11., novi footer + Einsatzgebiet linkovi). Svih 5 "Indeksiranje zatraženo".
- Google Maps javno: naziv **"Niktos"** (promjena vidljiva), 5,0 ★, 1 recenzija (Bojan Kabic), zadnja objava profila 12.11. → uvjet za Bing Places "Sync with Google" ispunjen.
- Bing Maps "Niktos Ludwigsburg": još bez poslovne kartice.
- Gelbe Seiten "Niktos" + Ludwigsburg: i dalje 0 Treffer (15 dana nakon potvrde 13.11.) → Nikola: provjeriti mail Verlaga ili nazvati podršku.
- Das Örtliche "Niktos" Ludwigsburg: i dalje nema unosa → Nikola zove Verlag Karl Leitermeier (0711 66780, Auftrag 1581985).
- Sljedeće: philippritschel.de provjera 4.12.; snapshot ~10.12.2026 (prve impresije "webdesign <ort>", CTR članka o cijenama).

## 30.11.2026 – GSC čistoća indeksa
- Izvještaj: `Izvjestaji/Niktos/seo/2026-11-30_gsc-ciscenje.md`. Svih 51 URL-ova iz sitemapa indeksirano (API, canonical = vlastiti URL), sitemap Erfolgreich, ručne mjere i sigurnosni problemi: nema.
- Stari ostaci u indeksu: 14 stranica deutsch-richtig-demo.niktos.com + /cookie-richtlinie-eu/ (301 na /datenschutzerklaerung/, recrawl zatražen 30.11.). Oboje je u GSC Uklanjanja već od 02.11.2026 ("Vorübergehend entfernt", vrijedi ~6 mj.).
- Hostinger (provjereno 30.11.): deutsch-richtig-demo.niktos.com više ne postoji (nema websitea/subdomene, DNS se ne razrješava) → Google ga trajno izbacuje sam. Mapa `public_html/deutsch-richtig/` (Lovable projekt) NIJE taj demo i ostaje netaknuta (pravilo: ne dirati).
- Otvoreno (čeka OK): jedno-skok www → apex 301 u `.htaccess`; opcionalno 301 za `/index.html` i stare WP query parametre.
- 30.11.2026 (Nikola, izričito): mapa `public_html/deutsch-richtig/` (stari Lovable izvorni kod, javno čitljiv npr. package.json) **obrisana** preko hPanel File Managera u koš za smeće (Trash bin, ne trajno). Provjera: API "Directory does not exist", /deutsch-richtig/ i /deutsch-richtig/package.json → 404, niktos.com → 200.

## 30.11.2026 – Status to-do (Gmail + javne provjere)
- 11880: Nikola je 28.11. odbio ponudu Uwe Franza (mail). Franz: "Tür geschlossen", besplatni unos ostaje samo s nazivom/mjestom, bez linkova na partnerske portale. → ZATVORENO.
- Gelbe Seiten: i dalje 0 Treffer (17 dana nakon potvrde 13.11.), nikakav mail od Verlaga osim potvrde. → nazvati podršku.
- Das Örtliche: i dalje nema unosa, nikakav novi mail. → nazvati Verlag Karl Leitermeier (0711 66780, Auftrag 1581985).
- Bing Maps: još bez kartice (samo adresna točka). Nema maila od Bing Places. → "Sync with Google" u Bing Places.
- Apple Business / Yelp: nema maila → nije napravljeno.
- NOVO (GSC mail 25.11.): "Metapodaci slike" – 3 nekritična upozorenja: nedostaje `license`, nedostaje `acquireLicensePage`, nevažeća vrsta objekta za `creator` (ImageObject). → popraviti u `scripts/build.js`/`src/components.js` (imageObject).
- Facebook stranica (side session 24.11.): status nepoznat, link na stranicu (sameAs/footer) još nije dodan.
