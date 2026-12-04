# SKEIN: sažetak projekta za naredne sesije

Stanje na dan 4. 12. 2026. Ovaj fajl je polazna tačka svake nove sesije: posle njega nije
potrebno čitati prethodne razgovore ni ceo kod.

- Sav kod i svi dokumenti su spojeni na `main`.
- `npx tsc --noEmit`, `npm run lint` i `npm run build` prolaze.

## 0. Kako početi novu sesiju

1. Pročitaj ovaj fajl, zatim `CLAUDE.md` i `docs/ART_DIRECTION.md`. Ostali kod čitaj samo
   po potrebi, i samo deo koji ti treba.
2. Sajt je završen. Ne ponavljaj Phase 0 iz `PROMPT.md`, ne pravi projekat ispočetka i ne
   menjaj verzije paketa bez razloga.
3. Radi na novoj grani napravljenoj od `main`. Vlasnik sam spaja pull requestove.
4. U novom kontejneru prvo pokreni `npm install`.
5. Radi u jednoj niti, po pravilima iz `CLAUDE.md` (odeljak „Working Mode and Usage Budget")
   i odeljka 8 ovog fajla.
6. Ako u zadatku vlasnika nešto nije jasno, pre početka postavi pitanja kroz AskUserQuestion.

### Gotova prva poruka za novu sesiju

Vlasnik kopira ovaj tekst i na mestu tačaka dopiše svoje izmene:

```text
Ovo je nastavak projekta SKEIN: sajt je već napravljen i spojen na main. Prvo pročitaj
docs/SESSION_SUMMARY.md, zatim CLAUDE.md i docs/ART_DIRECTION.md; ostali kod čitaj samo
po potrebi. Ne ponavljaj Phase 0 iz PROMPT.md i ne pravi projekat ispočetka. Radi u jednoj
niti, po pravilima iz CLAUDE.md.

Ovo želim da izmenim:
1. ...
2. ...

Ako ti nešto nije jasno, pre početka mi postavi pitanja kroz AskUserQuestion. Posle svakog
koraka koji radi uradi commit i push na svoju granu. Na kraju ažuriraj
docs/SESSION_SUMMARY.md i otvori pull request ka main.
```

## 1. Šta je ovaj projekat

SKEIN je portfolio sajt za fiktivnu kompaniju koja gradi stelaratore (fuzija): jedna
stranica, sedam poglavlja i jedna neprekidna 3D scena iza teksta, koja se menja dok
korisnik skroluje. Cilj je nivo Awwwards Site of the Day. Tehnologije, arhitektura i
vizuelni identitet su objašnjeni u `docs/TECH_AND_IDENTITY.md`.

## 2. Dokumenti u repozitorijumu

| Fajl | Čemu služi |
| --- | --- |
| `CLAUDE.md` | Obavezna pravila projekta; Claude Code ga čita automatski. |
| `docs/ART_DIRECTION.md` | Obavezna specifikacija: tokeni, motion jezik, store, zajedničke komponente, raspored poglavlja. |
| `docs/SESSION_SUMMARY.md` | Ovaj fajl: stanje, preostali posao, način rada. |
| `docs/TECH_AND_IDENTITY.md` | Kako su tehnologije korišćene i šta je identitet sajta. |
| `PROMPT.md` | Originalni brief za izgradnju od nule. Važi kao kreativni nivo, ali se njegove faze ne izvršavaju ponovo. |
| `docs/PROMPT-better.md`, `docs/CLAUDE-better.md` | Šabloni za neki budući, drugi sajt. Za ovaj projekat se ne koriste. |
| `.agents/skills/gsap-*/SKILL.md` | GSAP skillovi; pročitati odgovarajući pre pisanja GSAP koda. Ne menjati ni brisati. |

## 3. Šta je napravljeno

### Brend i sadržaj

SKEIN je fiktivna kompanija koja gradi stelaratore. Glas brenda koristi rečnik tkanja
(thread, wind, tension, loom, tie in). Sav tekst sajta je u `lib/content.ts`, a konstante
sajta i ime za kredit u `lib/site.ts`.

### Dizajn sistem

- `app/globals.css`: tokeni boja (void, bone, ash, plasma, ember, glow, cryo), fluidna
  tipografska skala, klase `type-*`, mreža `grid-page`, zaštitna senka `text-shade`.
- Fontovi kroz `next/font`: Fraunces (display), Instrument Sans (tekst), Martian Mono (labele).
- `lib/palette.ts` preslikava boje za shadere.
- `lib/gsap.ts`: jedina registracija GSAP pluginova i motion jezik (`EASE`, `DURATION`, `STAGGER`, `MEDIA`).

### Temelj

- `lib/store.ts`: deljeni promenljivi store (skrol, poglavlja, pinovi, pointer, toplota,
  drag, sidra labela, učitavanje, kvalitet, zvuk) i događaji `on` / `emit`.
- `components/ScrollRuntime.tsx`: ScrollSmoother, pointer i resize listeneri, sat učitavanja.
- `components/ChapterTracker.tsx`: napredak po poglavljima i glavno vreme scene.
- `lib/loadClock.ts`: stvarne faze učitavanja; preloader se sam oslobađa posle 12 s ili ako
  se scena ne učita.
- `lib/quality.ts`: četiri nivoa kvaliteta i izbor početnog nivoa po uređaju.

### 3D scena (`components/webgl/`, `shaders/`)

- `Scene.tsx`: jedan Canvas, proba uređaja, nivoi kvaliteta, `PerformanceMonitor`, pauza kad
  je tab sakriven, zamena pri gubitku konteksta, parametar `?tier=`.
- `Director.tsx`: režija kamere i svih parametara scene po skrolu (keyframe trake), kadriranje
  za portret, pointer u prostoru scene, bljesak pri paljenju.
- `Particles.tsx`, `systems/ParticleSystem.ts`, `shaders/particles.glsl.ts`: GPGPU čestice
  (65 do 590 hiljada po nivou), tri oblika (nit, skein, razboj), crtane kao linije i tačke.
- `Plasma.tsx`, `shaders/plasma.glsl.ts`: jezgro i ljuske plazme sa šarom duž linija polja.
- `Machine.tsx`, `shaders/machine.glsl.ts`, `systems/coilGeometry.ts`: pet slojeva mašine,
  presek koji se otvara skrolom, sidra za DOM labele.
- `Wordmark.tsx`: natpis SKEIN u dubini scene.
- `Effects.tsx`: bloom, hromatska aberacija, zrno, vinjeta, tone mapping, po nivou kvaliteta.
- `lib/stellarator.ts` i `shaders/skein.glsl.ts`: isti matematički model oblika za CPU i GLSL.

### Poglavlja (`components/chapters/`)

| # | Poglavlje | Fajlovi | Sadržaj |
| --- | --- | --- | --- |
| 01 | Thread (hero) | `ThreadChapter.tsx`, `thread/` | H1, uvod, tri brojke, definicija reči, paralaksa |
| 02 | Tension | `TensionChapter.tsx`, `tension/` | visina 320svh; tri tvrdnje u levoj polovini, poređenje 4 ms / 2,1 s, citat |
| 03 | Winding | `WindingChapter.tsx`, `winding/` | pin +400%; presek mašine, šest slojeva, labele na 3D sidrima, završna brojka |
| 04 | Ignition | `IgnitionChapter.tsx`, `ignition/` | pin +300%; dugme „Hold to heat" (miš, dodir, tastatura), brojač, faze |
| 05 | Inside | `InsideChapter.tsx`, `inside/` | pin +400%; tekst dolazi iz dubine i prolazi pored kamere |
| 06 | Yield | `YieldChapter.tsx`, `yield/` | uvod sa brojkama, pinovana horizontalna mapa puta, pet slika crtanih u canvasu |
| 07 | Tie-in | `TieInChapter.tsx`, `tie-in/` | visina 160svh; rotacija zvezde prevlačenjem, forma sa validacijom i stanjem uspeha |

### Okvir sajta (`components/chrome/`)

Preloader, zaglavlje sa navigacijom poglavlja i linijom napretka, prekidač zvuka (pamti izbor
u `sessionStorage` pod ključem `skein:sound`), kursor, footer.

### Ostalo

- Zvuk: `lib/audio/` (Web Audio, sintetizovan, isključen dok korisnik ne klikne).
- Zamena bez WebGL-a: `components/SceneFallback.tsx` i `lib/fallbackArt.ts` (SVG linije polja).
- Metadata: `app/opengraph-image.tsx`, `twitter-image.tsx`, `icon.tsx`, `apple-icon.tsx`,
  `robots.ts`, `sitemap.ts`, `manifest.ts`.
- Zajedničke komponente: `components/motion/SplitReveal.tsx`, `Reveal.tsx`,
  `components/ui/ChapterMark.tsx`, `Stat.tsx`, `Magnetic.tsx`.
- Alati za proveru: `scripts/shots.mjs` (screenshotovi) i `scripts/flow.mjs` (scenario-test).

## 4. Gde se šta menja

| Želiš da promeniš | Fajl |
| --- | --- |
| Tekst bilo gde na sajtu | `lib/content.ts` |
| Ime u footeru, naziv i opis sajta | `lib/site.ts` |
| Boje | `app/globals.css` (`@theme`) i `lib/palette.ts` (za shadere); menjati oba |
| Fontove | `app/layout.tsx` (`next/font`) i `app/globals.css` (`@theme inline`) |
| Veličine i stil teksta | `app/globals.css` (tokeni `--text-*` i klase `type-*`) |
| Krive i trajanja animacija | `lib/gsap.ts` (`EASE`, `DURATION`, `STAGGER`) |
| Raspored i animacije jednog poglavlja | `components/chapters/<Ime>Chapter.tsx` i njegov folder |
| Dužinu pinovanog poglavlja | `end: "+=…%"` u `winding/WindingMotion.tsx`, `ignition/IgnitionStage.tsx`, `inside/InsideMotion.tsx` |
| Kameru, kadar i šta scena radi u kom poglavlju | `components/webgl/Director.tsx` (trake) |
| Izgled čestica | `shaders/particles.glsl.ts`, `components/webgl/systems/ParticleSystem.ts` |
| Izgled plazme | `shaders/plasma.glsl.ts`, `components/webgl/Plasma.tsx` |
| Mašinu u preseku | `components/webgl/Machine.tsx`, `shaders/machine.glsl.ts`, `components/webgl/systems/coilGeometry.ts` |
| Natpis SKEIN u sceni | `components/webgl/Wordmark.tsx` |
| Bloom, zrno, vinjetu | `components/webgl/Effects.tsx` |
| Broj čestica i kvalitet po uređaju | `lib/quality.ts` |
| Preloader, zaglavlje, navigaciju, kursor, prekidač zvuka, footer | `components/chrome/` |
| Zvuk | `lib/audio/` |
| OG sliku i ikone | `app/opengraph-image.tsx`, `app/twitter-image.tsx`, `app/icon.tsx`, `app/apple-icon.tsx` |
| Sliku kad nema WebGL-a | `components/SceneFallback.tsx`, `lib/fallbackArt.ts` |

Vreme scene je u jedinicama poglavlja (indeks poglavlja + napredak u njemu). Zato promena
visine sekcije ili dužine pina pomera i ono što scena radi; posle takve promene proveri
trake u `Director.tsx`.

## 5. Namerna odstupanja od `docs/ART_DIRECTION.md`

Ovo nisu greške i ne treba ih „popravljati" bez razloga:

- Hero nema oznaku „01 — Thread", jer je zaglavlje već prikazuje.
- Nativni kursor ostaje vidljiv; prilagođeni kursor je dodatak uz njega.
- Navigacija poglavlja se otvara klikom, Enterom ili hoverom, ne samim fokusom.
- `components/motion/Reveal.tsx` animira samo `opacity` (ne `autoAlpha`), da sakrivena dugmad
  i polja forme ostanu dostupni tastaturi.
- U Yield poglavlju tekst prekretnica je `text-bone` umesto `text-ash`, zbog kontrasta preko
  svetlih niti.

## 6. Šta je provereno, a šta nije

Provereno:

- Type check, lint i produkcijski build prolaze; produkcijski server radi bez grešaka u konzoli.
- Screenshotovi u headless Chromiumu na 390, 768, 1440 i 1920, ali ne svako poglavlje na svakoj širini.
- Scenario-test: jedan H1, redosled naslova, držanje dugmeta podiže temperaturu, forma
  prijavljuje greške i prelazi u stanje uspeha.
- Osvežavanje usred stranice vraća poziciju skrola.
- Varijanta za smanjeno kretanje, viđena samo u poglavlju Winding.

Nije provereno:

- Frame rate na pravom GPU-u i na pravim telefonima (u cloudu je WebGL softverski).
- Zvuk: niko ga nije čuo.
- Safari i Firefox.
- Gubitak WebGL konteksta u praksi.
- Mobilna adresna traka i pinovana poglavlja na pravom telefonu.
- Stanja kursora, sakrivanje zaglavlja pri brzom skrolu, „Sound paused" posle osvežavanja.
- Paljenje do kraja i prelaz naslova u „It holds." (test je stigao do oko 88 miliona stepeni).
- Tabovanje kroz polja forme posle ispravke u `Reveal.tsx` (test nije ponovljen).
- Poslednje izmene bez novog screenshota: Tension posle premeštanja teksta, Tie-in na
  telefonu, panel navigacije, duže niti u Yield.

## 7. Šta još treba uraditi

Izmene koje vlasnik napiše u prvoj poruci nove sesije imaju prednost nad ovom listom.
Prioritet P1 je najvažniji; uz svaku stavku su fajlovi koje treba dirati.

### P1: uslovi iz briefa koji nisu ispunjeni

1. **Test na pravim uređajima i podešavanje nivoa kvaliteta.** Otvoriti Vercel preview na
   laptopu i telefonu, uporediti `?tier=low|medium|high|ultra`, pa prilagoditi brojeve.
   Fajlovi: `lib/quality.ts`, `components/webgl/Scene.tsx`.
2. **Merenje performansi.** Izmeriti draw pozive, broj trouglova i čestica, veličinu paketa
   (scena je oko 1 MB) i vreme glavne niti. Fajlovi: `components/webgl/*`, `lib/quality.ts`.
3. **Kontrast teksta preko scene (WCAG AA).** Proći svako poglavlje u više tačaka skrola.
   Najrizičnija mesta: Tension, Inside, Yield, Ignition pri visokoj toploti.
   Fajlovi: `components/webgl/Director.tsx` (trake `PARTICLE_ALPHA`, `PLASMA`, `SHIFT`),
   `app/globals.css` (`text-shade`), fajlovi poglavlja.
4. **Pregled svih poglavlja na svih pet širina** (375, 768, 1024, 1440, 1920). Širina 1024
   nije snimljena nijednom. Fajlovi: `components/chapters/*`, `Director.tsx` (`FIT`, `SHIFT`, `RISE`).
5. **Pristupačnost.** Ponoviti tabovanje kroz ceo sajt, proveriti čitač ekrana, fokus u
   navigaciji i live regione u Ignition i formi.
   Fajlovi: `components/chrome/ChapterNav.tsx`, `components/chapters/ignition/*`,
   `components/chapters/tie-in/*`.
6. **Zvuk.** Poslušati i doterati nivoe i boju po poglavljima. Fajlovi: `lib/audio/bed.ts`,
   `voices.ts`, `engine.ts`.
7. **Nezavisni recenzenti** koje brief traži (dizajn, performanse, pristupačnost, mobilni,
   kvalitet koda). Pokretati ih jednog po jednog; videti odeljak 8.

### P2: poznate slabosti

8. **Winding na telefonu:** prazan pojas između mašine i teksta.
   Fajlovi: `components/webgl/Director.tsx`, `components/chapters/winding/*`.
9. **Yield:** niti u pozadini su izgledale kao kratke crtice; produžene su, rezultat nije
   pogledan. Fajlovi: `Director.tsx` (`STREAK`, `FLOW`), `shaders/particles.glsl.ts` (`loomShape`).
10. **Zaglavlje u smanjenom kretanju** ostaje providno preko sadržaja.
    Fajl: `components/chrome/Header.tsx`.
11. **Upozorenje `THREE.Clock`** u konzoli dolazi iz R3F 9.8.2. Rešiti filtriranjem ili
    sačekati novu verziju R3F. Fajl: `components/webgl/Scene.tsx`.
12. **Dupliran kod:** `components/chapters/yield/YieldStats.tsx` ponavlja markup iz
    `components/ui/Stat.tsx`, a `CountUp` živi u `components/chapters/tension/`. Premestiti
    `CountUp` u `components/motion/` i dati `Stat` mogućnost da primi čvor.
13. **Natpisi u slikama poglavlja Yield** („Fig. 02", „Poincaré section") nisu u
    `lib/content.ts`, a grčka slova padaju na sistemski font.
    Fajlovi: `components/chapters/yield/plates/*`.
14. **Labele u Winding:** proveriti da se ne preklapaju pri svim veličinama.
    Fajlovi: `components/webgl/Machine.tsx` (sidra), `components/chapters/winding/LayerLabels.tsx`.
15. **Inline `uniforms` objekti** u `components/webgl/Plasma.tsx` prave se pri svakom
    renderu; prebaciti u `useState` kao u `Wordmark.tsx`.

### P3: poliranje do nivoa Awwwards

16. **Izgled plazme:** boja je pomalo ravna i „mesnata"; dodati belo-usijane vrhove i više
    dubine. Fajlovi: `shaders/plasma.glsl.ts`, `shaders/particles.glsl.ts`, `Effects.tsx`.
17. **Prelazi između poglavlja:** pregledati svaki prelaz u pokretu i doterati trake u `Director.tsx`.
18. **Tunel u Inside:** proveriti da ne izgleda kao „kosa" i da tekst ostaje čitljiv.
19. **Pinovana poglavlja:** proveriti ritam i dužinu pinova (Winding 400%, Ignition 300%, Inside 400%).
20. **Kredit:** upisati pravo ime u `lib/site.ts` (`SITE.credit`, trenutno „Your Name").
21. **Odluka o dev skriptama:** `scripts/shots.mjs` i `scripts/flow.mjs` ostaju u repou kao
    alat; obrisati ih ako ne treba da budu u finalnoj verziji.

## 8. Način rada i potrošnja limita

Vlasnik je na Pro planu, pa je limit od 5 sati mali. U prvoj sesiji je 8 paralelnih agenata
dva puta potrošilo ceo limit za par minuta. Zato važi:

- Glavna nit je podrazumevana za sav povezan posao.
- Agent samo za zadatak koji je velik, izolovan (svoji fajlovi) i može kratko da se opiše.
  Pre pokretanja vlasniku reći koji zadatak dobija i zašto.
- Agenti idu jedan po jedan, nikad paralelno: paralelni troše približno isto tokena, ali
  limit potroše za par minuta, a svaki agent prekinut na pola posla pri nastavku ponovo
  plaća ceo svoj kontekst.
- Ako agentu ostane malo posla, dovršiti ga u glavnoj niti.
- Kontekst držati malim: fajl čitati jednom i samo deo koji treba; screenshot jedno
  poglavlje i jedna širina po pokretanju.
- Posle reseta limita ili duže pauze nastaviti tačno jednu stvar.
- Commit i push posle svakog koraka koji radi. Na kraju sesije ažurirati ovaj fajl i
  predložiti novu sesiju.

## 9. Tehničke napomene i zamke

Pokretanje i provera u cloudu:

- `npm install`, zatim `npx next dev -p 3000`.
- Za screenshotove je brži produkcijski build: `npm run build`, pa `npx next start -p 3000`.
  Pre toga `pkill -f next-server`, inače stari proces drži port 3000 i služi stari build.
- `node scripts/shots.mjs <folder> --chapter=<id> --offsets=0,1,2 --size=1440x900 --boot=16000 --wait=3500`;
  za telefon `--size=390x844 --mobile`, za smanjeno kretanje `--reduced`, za nivo kvaliteta
  `--url="http://localhost:3000/?tier=medium"`. Folder za slike neka bude u scratchpad-u, ne u repou.
- `node scripts/flow.mjs <folder>`: preloader, tastatura, držanje dugmeta, forma.
- WebGL u kontejneru je softverski (SwiftShader): scena se učitava 15–25 s, a frame rate
  tamo ništa ne znači.
- Ne pokretati `playwright install`: Chromium je već u kontejneru i odgovara Playwrightu 1.63.0.

Zamke:

- `next.config.ts` ima `agentRules: false`; bez toga `next dev` sam upisuje `AGENTS.md`.
- TypeScript ostaje na 6.0.3, jer lint stack ne podržava 7.x.
- Lint (React Compiler pravila) zabranjuje menjanje memoizovanih vrednosti i čitanje ref-ova
  tokom rendera: uniforme se pišu kroz ref-ove ili instance klasa.
- `position: fixed` mora biti van `#smooth-content`; `sticky` ne radi unutar ScrollSmoother-a,
  pa se pinuje ScrollTriggerom.
- Pinovana poglavlja koriste obrazac `data-pinned` + Tailwind varijanta `in-data-pinned:`
  (primer: `WindingChapter.tsx` i `winding/WindingMotion.tsx`). Pinuje se unutrašnji
  `[data-…-stage]`, ne cela sekcija, da `ChapterTracker` uračuna razmak pina.
- `ChapterTracker` se montira posle sadržaja i ima `refreshPriority: -1`, da se osvežava
  posle svih pinova.
- `Wordmark.tsx`: `document.fonts.load` dobija samo prvo ime iz `--font-fraunces`; ako dobije
  i rezervni font, baca NetworkError.
- `html` ima `overflow-x: clip`, jer `text-shade::before` izlazi 3rem van bloka i na
  telefonu širi stranicu.
- `?tier=low|medium|high|ultra` fiksira nivo kvaliteta i gasi `PerformanceMonitor`.

## 10. Preferencije vlasnika

- Komunicira na srpskom; kod, komentari i tekst sajta su na engleskom.
- Pre većeg zadatka želi pitanja kroz AskUserQuestion, sa preporučenom opcijom.
- Kad traži „ukratko", odgovor treba da bude kratak.
- Štednja tokena mu je važnija od brzine.
- Lokalno radi na Windowsu i pokreće `npm run dev`; pull requestove spaja sam na GitHubu.
- Vercel povezuje i proverava sam; Claude ne deploy-uje.
