# Sprint P2a — Sfogliabile mappato nel prodotto (integrazione P2)

> Spec per agente (Fable 5 / Claude Code). Repo spec: `Paolocesareo/editorkit-specs`. Codice: `Paolocesareo/editorkit` (privato).
> Owner proposto: frontend Fable 5, backend estrazione XML Kimi Code. Orchestratore verifica su staging.
> Origine: sfogliabile mappato dimostrato end-to-end in `/test/sfogliabile-mappato` su Giornale di Lecco 18/05 (80 pagine, 208 articoli). Modello coordinate OPS validato.

---

## 1. PERCHÉ

Oggi la pagina edizione FlipKit ha solo embed Heyzine: si sfoglia, non si clicca. VNP invece rende cliccabili i titoli con manina → apre reader articolo. È valore alto per il lettore locale ("clicco il titolo che mi interessa").

Il test `/test/sfogliabile-mappato` ha dimostrato che con l'XML OPS (GN4/Miles33, articoli+coord percentuali, origine alto-sinistra, regola doppia-pagina `x>100 → pagina+1`) possiamo renderizzare gli articoli come rettangoli cliccabili sopra il PDF, precisi. Questo sprint lo porta nel prodotto: **si affianca** all'embed Heyzine con un toggle "vista sfogliabile / vista mappata".

## 2. SCOPE

### Entra
1. **Toggle vista** sulla pagina edizione esistente: default = sfogliabile (Heyzine, invariato); alternativa = mappata (PDF renderizzato + overlay rettangoli cliccabili).
2. **Modello dati**: nuova tabella `edition_articles` (migration 011).
3. **Ingestione XML → coords in DB**: step post-ingestione async (`EdgeRuntime.waitUntil`, pattern `ingest-edition` Sprint 06b), nuova Edge Function `ingest-articles`.
4. **Sorgente XML pilota = upload manuale admin** accanto al PDF nell'onboarding. Endpoint POST HTTP da OPS = sprint separato.
5. **Regola doppia-pagina**: `x>100 → pagina+1, x'=(x-100)`, applicata identica al test (validata su 208 articoli reali).
6. **Articolo a-cavallo piega**: dopo normalizzazione `x+w>100` → `spans_pages=true`, rettangolo duplicato su pagina sinistra E destra con clipping.
7. **Vista mappata**: PDF client-side + overlay percentuale; click → `external_url` in nuova scheda (`_blank`, `noopener`), fallback tooltip se URL assente (§3.1, baseline VNP).
8. **Backfill**: edizioni senza XML restano solo sfogliabili (toggle nascosto).

### NON entra
Endpoint POST automatico OPS; reader articolo interno (P2 vero); inserto Corriere dei Territori (`_099.pdf`); editing manuale coordinate; ricerca per titolo articolo.

## 3. NODI

- **3.1 Click behavior — DECISO**: replica VNP, `external_url` in nuova scheda; fallback tooltip.
- **3.2 Libreria PDF — RISOLTO in sprint** (vedi Esito §A).
- **3.3 Toggle UX — APERTO**: attende design Paolo. Implementata la proposta agente (coppia "Sfoglia/Articoli" nella toolbar sfogliatore Sprint 05d, default sempre sfogliabile), facile da spostare.

## 4. MODELLO DATI — `edition_articles` (migration 011)

Colonne: `id` uuid pk, `edition_id` fk→editions cascade, `article_ops_id` text, `page_number` int (pagina logica DOPO normalizzazione), `x/y/w/h` numeric(6,2) (percentuali, x∈[0,100] dopo normalizzazione), `spans_pages` bool, `title` text, `external_url` text, `raw_xml` jsonb (blocco `<media>` originale), `created_at`.
Indici: btree (edition_id, page_number), btree (article_ops_id), unique (edition_id, article_ops_id).
RLS: vedi Esito §C (divergenza segnalata).

## 5. INGESTIONE

- Bucket privato `edition-articles-xml`, path `{slug}/{date}.xml` (stessa convenzione del PDF).
- Onboarding admin: campo file XML opzionale; upload via signed upload URL (upsert).
- `ingest-edition`, dopo `ready`, triggera `ingest-articles` (che esce silenziosamente se l'XML non c'è).
- `ingest-articles`: parse XML OPS, normalizzazione, upsert idempotente a batch, gestione `action="delete"`, log esiti (letti/parsati/shiftati/spans/upsert/errori).
- Re-trigger manuale senza riconversione Heyzine: `POST /api/ingestion/trigger-articles` (admin-gated).

## 6. FRONTEND

- Pagina edizione: query `edition_articles` col client utente (RLS), toggle solo se ≥1 riga; signed URL del PDF (2h) generata server-side solo in quel caso.
- `MappedReader` (componente prodotto): pdf.js 5.7 npm, documento unico lazy (range request), fit-width con devicePixelRatio, overlay `left/top/width/height` in %, rettangoli discreti (bordo tenue, hover marcato), `<a target="_blank" rel="noopener noreferrer">` se `external_url`, altrimenti tooltip no-op. `spans_pages`: rettangolo su entrambe le pagine con clipping (sinistra fino al bordo, destra da x=0 larga x+w−100).

## 7. TEST

- `/test/sfogliabile-mappato` **invariata** (riferimento regressione).
- `/test/sfogliabile-mappato-full` (nuova): edizione intera GdL 18/05 col componente prodotto `MappedReader`, PDF per-pagina da test-assets, senza DB. `external_url` NON esposto (route pubblica, URL paywall restano server-side) → esercita anche il fallback tooltip.

## 8. CRITERI DI ACCETTAZIONE (verifica orchestratore su staging — #48)

1. Migration 011 applicata; `edition_articles` con RLS attiva.
2. Onboarding admin accetta XML opzionale → Storage `edition-articles-xml` → `ingest-articles` async.
3. `ingest-articles` popola Lecco 18/05: **208 righe, 11 spostate a pagina destra (x>100), 4 con `spans_pages=true`** (⚠ numeri corretti dai dati: la v1 della spec invertiva le etichette 11/4).
4. Pagina edizione Lecco 18/05 mostra il toggle; default sfogliabile; vista mappata precisa (verifica visiva Paolo, stesse pagine di /test/sfogliabile-mappato-full).
5. A-cavallo piega: rettangolo cliccabile su ENTRAMBE le pagine con clipping.
6. Click con `external_url` → nuova scheda (`_blank`, `noopener`); senza → tooltip, no-op.
7. Edizioni senza XML: toggle nascosto. Zero regressione Sprint 05/05x/06/06b/07.
8. Ri-caricare lo stesso XML non duplica (idempotenza).
9. Nessuna regressione auth/edicola/Heyzine/admin.
10. Migration committata, spec aggiornata. Disallineamento 005/006/007 NON toccato.

---

## ESITO SPRINT (agente Fable 5 — 16 luglio 2026)

Implementazione completa in PR: `Paolocesareo/editorkit#1` (branch `sprint-sfogliabile-mappato`).
Migration 011 **applicata** su `editorkit-prod`; Edge Function `ingest-articles` **deployata** (v1); `ingest-edition` **aggiornata** (v11, trigger articoli post-ready).

### A. Nodo 3.2 risolto — libreria PDF validata su PDF reale (99.5MB, 80 pagine)

Benchmark Chromium headless, pdfjs-dist 5.7 (npm, worker bundled):

| Config | Doc load | Primo render | Zoom | Heap JS | Scaricato |
|---|---|---|---|---|---|
| default (autofetch) | 572ms | 1063ms | 77ms | 11MB | 110MB in background |
| **lazy (range request)** — scelta | 353ms | 575ms | 74ms | 11MB | ~2MB/pagina (13.6MB per 6 pagine) |
| server senza Range | 707ms | 594ms | 76ms | 11MB | 99.5MB obbligati |

Niente OOM, niente tiling server-side necessario. `react-pdf` scartato (wrapper superfluo). **Da confermare in staging**: che le signed URL di Supabase Storage rispondano ai Range header (standard S3, atteso sì; in caso contrario il fallback è il download intero, funzionante ma pesante).

### B. Criterio 8.3 corretto dai dati

XML reale GdL 18/05: 208 articoli, **11 = x>100 → spostati a pagina destra**, **4 = a cavallo piega (spans_pages=true)**, 0 malformati, 0 id duplicati, 0 fuori range, 0 senza URL/caption. Coppie a cavallo: 2→3, 12→13, 66→67 (×2).

### C. RLS `edition_articles` — divergenza segnalata (decisione Paolo)

La spec chiede "stessa logica entitlement di editions" MA la migration 010 (ricerca P1) ha aggiunto su `editions` una policy di lettura **pubblica** (`is_published AND processing_status='ready'`) che si somma in OR a quella per abbonati (002). Applicata la versione **conservativa: solo abbonati** (pattern 009 di `edition_pages_text`), perché `external_url` è il link lettura paywall OPS, indicato nel materiale sorgente come non esponibile pubblicamente. Se gli articoli mappati devono essere visibili anche agli anonimi, va aggiunta una policy gemella in migration successiva (una riga).
⚠ Segnalazione collegata ma separata: la policy pubblica 010 espone agli anonimi le righe INTERE di `editions`, incluso `heyzine_flipbook_id` — potenziale bypass del paywall sulla pagina edizione, preesistente a questo sprint. Da valutare fix dedicato.

### D. Bug preesistente corretto — trigger Edge Function senza JWT

Verificato empiricamente: il gate piattaforma (`verify_jwt: true`) risponde 401 `UNAUTHORIZED_NO_AUTH_HEADER` alle chiamate senza Authorization → il trigger Sprint 06b non poteva raggiungere `ingest-edition`. Aggiunto `Authorization: Bearer <anon key>` ai trigger (Next routes e inter-function); il gate applicativo resta `x-ingestion-token`.

### E. Verifiche eseguite dall'agente

- Build Next 16.2.4 (Turbopack) e lint puliti sui file dello sprint.
- Sandbox `/test/sfogliabile-mappato-full` pilotata headless: overlay presenti su tutte le pagine campione; articoli a cavallo renderizzati su entrambe le pagine con clipping corretto (screenshot verificati, incluse coppie 2→3 e 12→13).
- Smoke test `ingest-articles` deployata: gate JWT + token applicativo funzionanti.
- Advisor Supabase: nessun rilievo nuovo introdotto dalla migration.

### F. Resta per orchestratore/Paolo (#48)

1. Merge PR editorkit#1 → deploy staging Netlify.
2. Onboarding edizione **Lecco 18/05** via admin (NON esiste ancora in DB): PDF intero + XML pronti in `Downloads/gdl-18-05-full.pdf` (99.5MB, generato dai per-pagina) e `Downloads/gdl-18-05-articles.xml` sul PC di lavoro; l'XML è anche nel repo (`data/gdl-18-05-articles.xml`).
3. Verifica criteri §8 su staging (inclusi range request sulle signed URL, punto A).
4. Decisioni: UX toggle (§3.3) e visibilità pubblica articoli mappati (§C).
