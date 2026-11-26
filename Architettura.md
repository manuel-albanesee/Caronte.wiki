# Architettura

Caronte separa tre ruoli: il **coordinatore** che delimita il lavoro, gli **specialisti** che lo eseguono e la **verifica** che legge il risultato reale. Gli hook di Claude Code fanno rispettare le regole in punti precisi del flusso. Per i dettagli di ogni hook vedi [[Hook di riferimento]].

## Schema dei componenti

```text
Utente
  |
  v
Coordinatore (thread principale, Claude Code)
  |  prepara brief, piano, routing
  |--> Hook PreToolUse su Agent/Task ---> validate-agent-brief.cjs
  |--> Hook di budget su Read/Edit ----> coordinator-budget.cjs
  |
  v
Specialista (subagent)
  |  modifica solo i file del piano
  |  esegue solo: delivery.cjs check <id>
  |--> Hook enforce-worker.cjs (perimetro e comandi)
  |
  v
Verifica dell'orchestratore
  |  delivery.cjs review <id>  -> review.diff e riepilogo JSON
  |  icm.cjs check            -> ricevuta della fase ICM
  |  suite completa (solo orchestratore, dopo la revisione)
```

## Il coordinatore

Il coordinatore è la sessione principale di Claude Code. Legge la richiesta, decide se lavorare direttamente o delegare, prepara il brief e, quando la delega modifica file, il piano di consegna. I comandi `/indaga`, `/decisione` e `/implementa` preparano il mandato nel coordinatore e poi delegano tramite Agent.

Il coordinatore lavora direttamente solo sui task piccoli e deterministici. Oltre le soglie per turno, un hook nega le letture o le modifiche dirette e indica il profilo a cui delegare. Le soglie sono definite in [[Routing dei modelli]].

La finestra di contesto della sessione principale è configurata a 200.000 token. Le finestre di auto-compact non sono un limite di spesa.

## Gli specialisti

Il kit include quattro profili propri:

- `ricerca-haiku`: ricerca estesa con ritorno breve. Strumenti di sola lettura.
- `decisione-opus`: decisione tecnica precisa. Strumenti di sola lettura.
- `implementazione-haiku`: modifica meccanica con scope ristretto e test noto. Lettura, scrittura, Bash e PowerShell.
- `implementazione-sonnet`: implementazione circoscritta più articolata. Lettura, scrittura, Bash e PowerShell.

Oltre ai profili del kit, la policy ammette gli agent installati, inclusi gli specialisti ECC. Nella guida sono citati, tra gli altri, `ecc-tdd-guide` per la regressione, `ecc-build-error-resolver` per build e tipi JS/TS, `ecc-java-build-resolver` per Maven e Gradle, e i reviewer ECC per Java, C#, TypeScript e rischi trasversali. Il comando `node .claude/routing/policy.cjs` elenca gli agent installati con modello, origine e classi ammesse.

I worker inclusi sono foglie: non aprono altri agenti. I profili di sviluppo non estendono i permessi di Claude Code, e l'hook applica il perimetro di scrittura e i test mirati.

## Flusso di una delega

1. Il coordinatore sceglie la classe di lavoro e il profilo, poi scrive il brief con le sei sezioni (vedi [[Validazione dei brief]]).
2. Se la delega scrive file, il coordinatore crea un piano con `delivery.cjs plan`, che salva una baseline dei file dichiarati.
3. `validate-agent-brief.cjs` controlla brief, metadati, routing, FastSkillRetrieval, fase ICM e piano prima che Agent parta.
4. Il worker modifica i file dichiarati ed esegue solo `delivery.cjs check <id>`.
5. Il coordinatore esegue `delivery.cjs review <id>`, legge il diff e controlla la ricevuta. Vedi [[Consegna per diff]].
6. Solo dopo la revisione il coordinatore esegue la suite completa. Se la delega appartiene a una fase ICM, esegue anche il check della fase. Vedi [[Fasi ICM]].

## Componenti del kit

| Area | Percorso | Ruolo |
| --- | --- | --- |
| Hook | `.claude/hooks/*.cjs` | Punti di controllo collegati agli eventi di Claude Code. |
| Policy | `.claude/routing/policy.json` | Modalità, classi, tetti, limiti di scrittura e soglie del coordinatore. |
| Routing | `.claude/routing/policy.cjs` | Carica la policy, applica il routing e le soglie. |
| Consegna | `.claude/routing/delivery.cjs` | Piani, baseline, check, handoff e review. |
| ICM | `.claude/routing/icm.cjs` | Manifest, status, gate e check delle fasi. |
| Telemetria | `.claude/routing/telemetry.cjs` | Raccolta locale, report, dashboard e purge. |
| Dipendenze | `.claude/routing/dependencies.cjs` | Aggiornamento di ECC, RTK, FastSkillRetrieval e Headroom. |
| Indice skill | `.claude/routing/fsr-index.cjs`, `skill-suggest.cjs` | Indice FastSkillRetrieval e suggerimenti. |
| Filtro output | `.claude/routing/build-output.cjs` | Accorcia l'output verboso di test e build. |
| Contesto file | `.claude/routing/file-context.cjs` | Riletture dopo modifiche, per la telemetria. |
| Installer | `install.cjs`, `caronte.cjs` | Installazione, verifica, aggiornamento e avvio. |
| Procedure | `.claude/routing/ICM.md`, `CONSEGNA.md` | Regole operative per ICM e consegna. |

Il file `policy.json` è la fonte delle regole di routing. Senza di esso ogni delega viene respinta.

## Dati locali

I dati locali stanno in tre luoghi. Le dipendenze si trovano in `.caronte/`. Lo stato di consegna e le ricevute stanno nei metadati Git del worktree sotto `claude-routing-work`. La telemetria e lo storico del pannello stanno nei metadati Git sotto `caronte-telemetry/` e `caronte-sidebar/`. Vedi [[Telemetria e pannello]] per i dettagli.

## Copertura del validatore

Il validatore delle deleghe si applica a ogni Agent o Task del thread principale e alle sotto-deleghe dei worker gestiti dal kit. I flussi ECC nativi restano esenti per 30 minuti dopo una procedura `/ecc:` avviata nel thread principale. Il kit non può attestare la completezza di ogni possibile superficie esterna: fork manuali, skill di terze parti con fork e processi CLI separati non hanno la stessa copertura.

Vedi [[Dipendenze]] per la provenienza di ciascun componente e [[Contribuire]] per chi mantiene il progetto.
