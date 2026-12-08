# Decisioni architetturali (ADR)

Ogni scelta architetturale di PPU è registrata qui come ADR (Architecture Decision Record).

## Regole

- Un file per decisione: `NNNN-titolo.md`, numerazione progressiva.
- Struttura: contesto, decisione, alternative scartate, conseguenze, stato.
- Stati: **Proposta**, **Accettata**, **Superata da NNNN**.
- Un ADR accettato non si modifica. Se la scelta cambia, si scrive un nuovo ADR che lo supera e si aggiorna solo lo stato di quello vecchio.
- Per un nuovo ADR, parti da [`modello.md`](modello.md).

## Elenco

| N. | Titolo | Stato |
| --- | --- | --- |
| [0001](0001-cloudflare-al-posto-di-firebase.md) | Cloudflare (Workers, Pages, D1) al posto di Firebase | Accettata |
| [0002](0002-d1-relazionale-giurisdizione-ue.md) | D1 relazionale con giurisdizione UE | Accettata |
| [0003](0003-workspace-solo-identita.md) | Workspace solo per identità, ruoli nel database | Accettata, superata in parte da 0011 |
| [0004](0004-un-backend-mcp-e-rest.md) | Un solo backend con endpoint MCP e API REST | Accettata |
| [0005](0005-pwa-in-svelte.md) | PWA in Svelte, non Next.js né AppSheet | Accettata, superata in parte da 0013 |
| [0006](0006-beta-e-produzione-stesso-database.md) | Beta e produzione sullo stesso database, migrazioni retrocompatibili | Accettata |
| [0007](0007-un-installazione-per-gruppo.md) | Un'installazione separata per ogni gruppo | Accettata |
| [0008](0008-buona-strada-fonte-ufficiale.md) | Buona Strada fonte ufficiale, allineamento manuale tracciato nel registro | Accettata |
| [0009](0009-immagini-dei-distintivi-dal-worker.md) | Immagini dei distintivi scaricate e servite dal Worker | Accettata |
| [0010](0010-drizzle-per-le-query.md) | Drizzle per le query, schema nelle migrazioni SQL | Accettata |
| [0011](0011-accesso-solo-con-riga-in-utenti.md) | Accesso solo con una riga in `utenti` | Accettata |
| [0012](0012-formato-standard-di-import.md) | Formato standard per l'import degli associati | Accettata |
| [0013](0013-pwa-servita-dal-worker.md) | PWA servita dallo stesso Worker dell'API (supera l'hosting dell'ADR 0005) | Accettata |
