# Hook di riferimento

Questa pagina elenca gli hook che il kit registra in Claude Code. Il file `.claude/settings.routing.example.json` contiene la registrazione di riferimento. L'installer integra gli hook in `.claude/settings.local.json`, e l'hook RTK su Bash e PowerShell viene registrato dall'installer. Per verificare quali hook sono caricati nella sessione usa `/hooks`.

## Come leggere la tabella

- **Blocca** indica che l'hook può impedire l'operazione. Il hook del validatore delle deleghe risponde con una decisione di negazione e un motivo. Gli hook di task usano exit 2 con il motivo su stderr.
- **Errori interni**: la maggior parte degli hook non blocca in caso di errore interno, salvo dove indicato.
- `onFailure: block` nel file di esempio indica che un fallimento dell'hook viene trattato come blocco.

## Tabella degli hook

| Evento | Matcher | Script | Effetto | Quando blocca |
| --- | --- | --- | --- | --- |
| PreToolUse | `^(Agent\|Task)$` | `validate-agent-brief.cjs` | Valida il brief, la policy di routing, FastSkillRetrieval, la fase ICM e il piano di scrittura. Timeout 20 secondi. | Brief incompleto o con segnaposto, metadati non validi, classe, modello o specialista non ammessi, fase ICM con gate fallito, piano mancante o baseline cambiata. `onFailure: block`. |
| PreToolUse | `^(Bash\|PowerShell\|Monitor\|Skill\|Write\|Edit\|MultiEdit\|NotebookEdit)$` | `enforce-worker.cjs` | Applica il perimetro del worker. Timeout 15 secondi. | Un worker che scrive fuori dal piano (motivo `worker_scope`) o esegue un comando diverso da `delivery.cjs check <id>` (motivo `worker_command`). `onFailure: block`. |
| PreToolUse | `^(Read\|Grep\|Edit\|Write\|MultiEdit\|NotebookEdit\|Skill)$` | `coordinator-budget.cjs` | Conta letture e modifiche dirette del coordinatore nel turno. Timeout 10 secondi. | Oltre le soglie della modalità `balanced` o `strict`. Gli errori interni non bloccano. |
| PreToolUse | Bash e PowerShell (registrazione dell'installer) | `gateguard-rtk.cjs` | Su Bash esegue prima GateGuard di ECC, se attivo, poi riscrive il comando con RTK. Su PowerShell applica solo RTK. | Con `RTK_DISABLED` attivo, con RTK irraggiungibile, o in caso di errore interno (exit 2). Il GateGuard può negare il comando con la propria decisione. |
| PostToolUse | `^(Agent\|Task\|Bash\|PowerShell\|Edit\|Write\|MultiEdit\|NotebookEdit\|Monitor\|Skill)$` | `record-telemetry.cjs` | Registra l'esito e riduce l'output di test e build verbosi. Timeout 5 secondi. | Non blocca. Sostituisce l'output solo se supera le soglie del filtro. |
| PostToolUse | `^(Agent\|Task)$` | `coordinator-budget.cjs` | Aggiorna i contatori dopo una delega. Timeout 10 secondi. | Non blocca. |
| PostToolUseFailure | stesso matcher di PostToolUse sui tool | `record-telemetry.cjs` | Registra gli esiti falliti. Timeout 5 secondi. | Non blocca. |
| PermissionDenied | stesso matcher di PostToolUse sui tool | `record-telemetry.cjs` | Registra le negazioni dei permessi. Timeout 5 secondi. | Non blocca. |
| SubagentStop | nessuno | `record-telemetry.cjs` | Raccoglie l'uso registrato nel transcript del subagent. Timeout 5 secondi. | Non blocca. |
| SessionEnd | nessuno | `record-telemetry.cjs` | Raccoglie l'uso registrato nel transcript della sessione. Timeout 5 secondi. | Non blocca. |
| UserPromptSubmit | nessuno | `suggest-skills.cjs` | Azzera le soglie del coordinatore per il nuovo turno, propone classe e profilo, segnala i run ICM aperti e cerca skill nell'indice FastSkillRetrieval in sola lettura. Timeout 5 secondi. | Non blocca. |
| SubagentStart | nessuno | `delegation-context.cjs` | Aggiunge un promemoria breve del protocollo al subagent. Timeout 5 secondi. | Non blocca. Non interviene se ECC completo è attivo e il subagent non è gestito dal kit. |
| PreCompact | `auto` | `compact-focus.cjs` | Indica al riepilogo di compattazione cosa conservare. Non chiama il modello. Timeout 5 secondi. | Non blocca. |
| SessionStart | `^(startup\|resume)$` | `sync-dependencies.cjs` | Mostra lo stato della telemetria e di GateGuard con RTK, aggiorna le dipendenze e avvia l'indice FastSkillRetrieval in background. Timeout 125 secondi. | Non blocca. |
| TaskCreated | nessuno | `icm-task.cjs` | Verifica il marcatore ICM del task. | Run o fase inesistenti nel marcatore (exit 2). |
| TaskCompleted | nessuno | `icm-task.cjs` | Verifica che la fase abbia una ricevuta valida. Timeout 10 secondi. | Fase senza ricevuta `pass` valida o input cambiati dopo il check (exit 2). |

## Dettagli sugli hook principali

**validate-agent-brief.cjs.** È il controllo del brief. Legge il prompt della chiamata Agent o Task, ne verifica le sei sezioni e i metadati, e poi la policy. Le regole sono in [[Validazione dei brief]] e [[Routing dei modelli]]. Il motivo della negazione è restituito nel campo `permissionDecisionReason`, insieme all'elenco dei campi richiesti.

**enforce-worker.cjs.** Si attiva solo per i worker con un piano di consegna attivo. Blocca le scritture fuori dai file dichiarati e i comandi shell diversi dal comando di controllo del piano. Vedi [[Consegna per diff]].

**coordinator-budget.cjs.** Lavora solo sul thread principale. Non si applica ai subagent.

**gateguard-rtk.cjs.** Su Bash il modulo GateGuard riceve il payload originale e, se lo lascia passare, RTK riscrive il comando mantenendo gli altri argomenti. Il controllo dei permessi resta a Claude Code. RTK non può essere disattivato con `RTK_DISABLED`.

**record-telemetry.cjs.** Gestisce più eventi. Su PostToolUse riduce l'output di test e build verbosi se la variabile `CARONTE_FILTER_BUILD_OUTPUT` non vale `0`. La telemetria è descritta in [[Telemetria e pannello]].

**sync-dependencies.cjs.** Il messaggio di sessione riporta lo stato della telemetria, lo stato di GateGuard con RTK, gli aggiornamenti applicati e gli eventuali aggiornamenti disponibili per FastSkillRetrieval e Headroom. Vedi [[Dipendenze]].

**icm-task.cjs.** Un marcatore senza run o fase valide lascia passare il task se la lettura fallisce. Vedi [[Task e fasi ICM]].

## Registrazioni effettive

Il file di esempio registra tutti gli eventi della tabella. Le registrazioni effettive dipendono dall'installazione, dalle impostazioni del progetto, dai plugin e dalle policy gestite: per vedere quali hook sono caricati nella sessione usa `/hooks`. Le fonti non descrivono altri hook oltre a quelli elencati qui.

Per le superfici non coperte dai hook vedi [[Architettura]].
