# PPU — Progressione Personale Unitaria

Gestionale degli associati per gruppi scout AGESCI. I capi consultano e modificano i dati da una PWA o dal proprio assistente AI (server MCP). Progetto a codice aperto (AGPL-3.0): ogni gruppo installa la propria istanza con la stessa infrastruttura.

Il piano completo è in `docs/piano.md`. Le decisioni architetturali sono in `docs/adr/`. Prima di cambiare una scelta già registrata in un ADR, proponi un nuovo ADR invece di modificare quello esistente.

## Stack

- **Backend:** TypeScript su Cloudflare Workers. Un solo Worker con due ingressi sullo stesso livello di servizi:
  - endpoint MCP remoto (Streamable HTTP) per gli assistenti AI, con OAuth Google tramite `workers-oauth-provider`, limitato al dominio configurato;
  - API REST per la PWA.
- **Database:** Cloudflare D1 (SQLite), creato con `--jurisdiction eu`. La giurisdizione si imposta solo alla creazione.
- **Accesso ai dati:** Drizzle ORM per le query; `packages/worker/src/db/schema.ts` rispecchia le migrazioni, che restano la fonte di verità (ADR 0010).
- **File:** Cloudflare R2 con giurisdizione UE, per le immagini dei distintivi: il Worker le scarica dalla fonte e le serve alla PWA, che non chiama mai siti esterni (ADR 0009).
- **PWA:** Svelte + Vite + `vite-plugin-pwa` in `packages/pwa`, build statica servita dallo stesso Worker come asset statici (ADR 0013), protetta da Cloudflare Access (Google come provider, regola sul dominio). Il Worker verifica il JWT di Access su ogni chiamata della PWA. In modalità di test la PWA mostra "Scegli un ruolo" con gli utenti dei dati demo.
- **MCP admin:** strumenti riservati al webmaster (utenti, ruoli, unità, revisione dei tag).
- **Notifiche:** webhook in ingresso di Google Chat.
- **Test:** unit test + E2E con Playwright.
- **Strumenti:** Node.js 26, pnpm (workspace in `packages/*`), Biome per lint e formattazione (`pnpm check`).

## Regole di dominio (non negoziabili)

### Identità e permessi
- Google Workspace serve **solo** per identità e login. Nessun gruppo né attributo Workspace viene letto.
- Il login è riservato agli account del dominio configurato, ma **entra in PPU solo chi ha una riga nella tabella `utenti`** (ADR 0011). Una riga senza unità né ruoli è un capo con **lettura su tutto**. Chi non ha una riga riceve un errore che lo invita a chiedere al webmaster.
- Unità e ruoli stanno nella tabella `utenti` (chiave: email), gestita dal webmaster con l'MCP admin:
  - `unita`: una o più unità in cui il capo può modificare;
  - `accesso_completo`: modifica su tutte le unità;
  - `buona_strada`: può confermare l'allineamento con Buona Strada;
  - `webmaster`: accede all'MCP admin;
  - `beta_tester`;
  - `escluso`: accesso revocato (le righe non si cancellano).
- Il primo webmaster si inserisce a mano una volta, all'installazione (`docs/installazione/pipeline.md`).
- Ogni unità può avere più capi con gli stessi permessi.
- I dati di un capo li modifica il capo stesso o chi ha accesso completo.
- **I permessi si controllano sempre nel livello di servizi**, mai solo nella UI o nel prompt del modello. MCP e REST chiamano le stesse funzioni.

### Unità
Lupetti, Coccinelle, Esploratori, Guide, Clan (rover e scolte), Noviziato, Co.Ca. Le unità attive sono configurabili per gruppo: il file di configurazione crea quelle iniziali, poi si gestiscono dall'MCP admin (aggiunta, rinomina, disattivazione), con anteprima, conferma e registro.

### Flusso delle modifiche
- Ogni modifica passa da **anteprima prima/dopo → conferma esplicita** di chi la fa.
- **Anagrafica** (campi marcati "Buona Strada"): dopo la conferma il nuovo valore è subito operativo e la modifica entra nel registro con stato `da_riportare`. Un utente con ruolo `buona_strada`, **diverso dall'autore**, conferma poi di averla riportata su Buona Strada. Il vincolo vale per tutti, anche per chi ha accesso completo.
- **Presenze, progressione, tag:** salvati subito dopo la conferma, con registro.
- Nessuna cancellazione definitiva: solo archiviazione.
- Le operazioni di massa richiedono una conferma esplicita.

### Privacy (dati in gran parte di minori)
- Risposte minime di default: nome, unità, essenziale. Contatti visibili nella scheda.
- Codici fiscali e campi solo Buona Strada non compaiono nelle viste normali.
- Le letture di dati sensibili si registrano nella tabella `accessi`.
- Genitori/tutori archiviati automaticamente al compimento dei 18 anni.
- Dati sanitari: **fuori dal sistema**.
- I consensi sono campi sì/no, con il nome della finalità e non della lettera del modulo; gli strumenti li rispettano:
  - `informativa` (con `informativa_data`): informativa consegnata e firmata;
  - `consenso_attivita` (punto A): dati usati e diffusi per le attività associative (iscrizione, obblighi di legge, campi, eventi). Serve per l'iscrizione: se manca è un'anomalia da segnalare;
  - `consenso_immagini` (punto B): foto e video. Blocca la presenza nelle foto pubblicate, non la foto profilo interna;
  - `consenso_commerciale` (punto C): promozione commerciale del "Sistema AGESCI" (scout shop). PPU non fa promozione: si conserva solo per l'allineamento con Buona Strada.
- Mai dati reali nel repository, nei test, nelle fixture o nei log. Solo dati finti.
- Nessun livello gratuito di API AI che possa usare i dati per l'addestramento.

## Modello dati (sintesi)

- `associati`: id interno (chiave), codice censimento (univoco, facoltativo), anagrafica, unità attuale, residenza (indirizzo, CAP, comune, provincia), contatti, flag "riceve comunicazioni", privacy, stato (attivo/archiviato).
- `storico_unita`: associato, unità, anno scout.
- `tutori`: associato, ruolo (madre, padre, tutore, affidatario, altro), anagrafica, CF, contatti, collegamento facoltativo a un associato (capo che è anche genitore), archiviato.
- `relazioni`: due associati + tipo; l'inversa si crea in automatico.
- `anni_scout`: nome, data di inizio (data dei passaggi, variabile), attuale. Si crea con l'azione "Crea nuovo anno".
- `progressione`: voci dal catalogo di branca o voci libere (data, tipo, descrizione).
- `catalogo_progressione`: voci note per branca, versionate per data di aggiornamento del Regolamento metodologico (`versioni_regolamento`).
- `tipi_tag`: dal file di configurazione del gruppo, li decide il webmaster; il tipo `varie` (obbligatorio) raccoglie le proposte non categorizzate ed è il predefinito.
- `tag`: nome, tipo, stato (libero/ufficiale/archiviato), anno facoltativo, flag esclusivo, creato da. Qualsiasi capo crea e usa tag, quanti ne vuole dentro ogni tipo; il webmaster li rende ufficiali, li unisce o li archivia.
- `associati_tag`: associato, tag, anno scout, nota.
- `riunioni` e `presenze`: per ogni associato presente/assente/giustificato, motivazione facoltativa, registrabile anche prima della riunione.
- `utenti`: vedi sopra.
- `modifiche`: registro (autore, data, entità, campo, prima/dopo, canale MCP o PWA, stato Buona Strada, chi ha confermato).
- `accessi`: registro delle letture di dati sensibili.

## Convenzioni

- **Lingua:**
  - UI, documentazione e ADR in italiano.
  - Schema del database in italiano: tabelle, colonne e valori di dominio (`associati`, `unita`, `riunioni`, `'da_riportare'`), senza accenti. Anche le chiavi del file di configurazione del gruppo seguono lo schema.
  - Tutto il codice in inglese: nomi di file, funzioni, variabili e tipi, commenti (anche nell'SQL), percorsi e campi delle API, variabili d'ambiente, messaggi di log ed errori interni, descrizioni dei test.
  - I testi che l'utente legge sono UI e restano in italiano, anche quando li produce il codice (per esempio il `message` degli errori delle API).
- **Migrazioni:** lo schema esiste solo come migrazioni SQL numerate in `migrations/` (`wrangler d1 migrations`). Mai modifiche a mano sul database. Ogni migrazione deve funzionare sia con la versione corrente sia con la precedente (beta e produzione condividono lo stesso D1): prima si aggiunge, poi si toglie in una migrazione successiva. Se cambiano tabelle o colonne, nella stessa pull request si aggiorna anche lo schema Drizzle: un test confronta i due.
- **Dati iniziali** (dettagli in `seed/README.md`): branche, unità e tipi di tag dal file di configurazione del gruppo (esempio in `config/gruppo.esempio.json`, tradotto in SQL da `scripts/group-seed.ts`); `seed/base/` con il catalogo di progressione; dati finti per preview, test E2E e demo generati da `scripts/demo-seed.ts`, senza file SQL nel repository.
- **Configurazione:** dominio, nome del gruppo e branding in configurazione e segreti Cloudflare; branche, unità e tipi di tag nel file di configurazione del gruppo, che ognuno compila con ciò che gli serve e che si può riapplicare per aggiungere voci. Branche e tipi di tag cambiano solo dal file; per le unità il file vale per l'installazione, poi la fonte è il database, modificato dall'MCP admin (il file non sovrascrive le unità esistenti). Nessun valore specifico del gruppo nel codice.
- **ADR:** `docs/adr/NNNN-titolo.md` (contesto, decisione, alternative, conseguenze, stato). Un ADR accettato non si modifica: se ne scrive uno nuovo che lo supera.
- **Commit:** firmati con DCO (`git commit -s`). Pull request piccole, una cosa per volta.

## Ambienti e rilascio

- **preview:** per ogni PR, D1 separato con seed demo, identità simulata da una modalità di test del Worker attiva solo qui, test E2E Playwright.
- **beta:** al merge su main, sottodominio protetto da Access aperto solo agli utenti `beta_tester`; usa il D1 di produzione.
- **produzione:** promozione manuale da GitHub dopo il via libera dei tester.
- **demo pubblica:** istanza separata con dati finti, scelta del ruolo senza login, ripristino notturno, nessuna uscita esterna.
- Deploy **solo** da GitHub Actions, mai da una macchina locale.

## Fase attuale

Fase 0 — Fondamenta. Ordine suggerito:
1. Struttura del repository, README, LICENSE (AGPL-3.0), CONTRIBUTING con DCO.
2. ADR 0001–0008 dalle decisioni architetturali del piano.
3. Prima migrazione dello schema + seed base + seed demo.
4. Worker con login Google, lettura della tabella `utenti`, registro modifiche e accessi.
5. Pipeline GitHub Actions (lint, test, build, preview, E2E).
6. MCP admin.
7. Import degli associati da un CSV nel formato standard di PPU (ADR 0012); ogni gruppo converte il proprio foglio.

## Comandi

- `pnpm check`: lint e formattazione (Biome).
- `pnpm test`: test dello schema (SQLite in memoria con `node:sqlite`) e del Worker (Vitest nel runtime Workers).
- `pnpm typecheck`: controllo dei tipi TypeScript.
- `pnpm -s seed:group [file] > gruppo.sql`: SQL dei dati del gruppo dal file di configurazione (default: l'esempio).
- `pnpm -s seed:demo > demo.sql`: SQL dei dati finti da `scripts/demo-seed.ts`.
- `pnpm e2e`: test E2E Playwright contro `wrangler dev` con D1 locale e seed demo (con `E2E_BASE_URL` contro una preview).
- `pnpm --filter @ppu/worker db:local`: ricrea il D1 locale con migrazioni, configurazione d'esempio, seed base e dati demo.
- Pipeline (GitHub Actions) e configurazione per gruppo: `docs/installazione/pipeline.md`. La configurazione di deploy si genera con `scripts/wrangler-config.ts`.
- `pnpm --filter @ppu/pwa dev` / `build` / `typecheck`: PWA (Vite, svelte-check). I file `.svelte` sono esclusi da Biome.
- `PW_CHROMIUM_PATH=/percorso/chrome pnpm e2e`: E2E con un Chromium già installato (versione di Playwright diversa).
