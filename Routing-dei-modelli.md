# Routing dei modelli

Il file `.claude/routing/policy.json` traduce la scelta del modello in controlli verificabili. Il routing è obbligatorio: non si disattiva. Il coordinatore assegna a ogni delega una classe di lavoro, e il validatore verifica che modello, effort e specialista restino entro il tetto della classe.

## Modalità

La modalità si imposta nel campo `mode` della policy oppure con la variabile `CARONTE_DELEGATION`, che ha la precedenza.

- `balanced`: valore predefinito. Il coordinatore può fare piccole modifiche dirette entro le soglie.
- `strict`: vieta le modifiche dirette del coordinatore e riduce il numero di letture consentite.
- `off`: non è ammesso. Un valore residuo viene ignorato a favore del `mode` della policy.

Senza il file `policy.json` ogni delega viene respinta.

## Classi di lavoro

Ogni classe fissa un tetto (`maxModel` e, dove presente, `maxEffort`). Non è un elenco di agent. La parola chiave del prompt suggerisce la classe, ma la scelta finale spetta al coordinatore.

| Classe | Tetto modello | Tetto effort | Specialisti preferiti | Parole chiave di esempio |
| --- | --- | --- | --- | --- |
| `ricerca` | haiku | low | `ricerca-haiku`, `Explore` | trova, cerca, dove, chi chiama, mappa, elenca |
| `meccanica` | sonnet | low | `implementazione-sonnet` con effort low; `implementazione-haiku` solo per trasformazioni deterministiche con test | rinomina, sostituisci, typo, formatta, sposta |
| `sviluppo` | sonnet | nessun tetto di classe | `implementazione-sonnet`, `ecc-tdd-guide` | implementa, aggiungi, feature, refactor, estendi |
| `regressione` | sonnet | nessun tetto di classe | `ecc-tdd-guide`, `implementazione-sonnet` | regressione, bug, correggi, test fallisce, fix |
| `build` | sonnet | nessun tetto di classe | resolver ECC del linguaggio, `ecc-build-error-resolver`, `ecc-java-build-resolver` | build, compila, tsc, maven, gradle, errore di tipo |
| `revisione` | sonnet | nessun tetto di classe | reviewer ECC del linguaggio, `ecc-code-reviewer` | review, revisiona, audit, controlla il codice |
| `decisione` | opus | nessun tetto di classe | `decisione-opus`, oppure il coordinatore se la sessione è già Opus | decidi, scegli, architettura, migrazione, trade-off |

Solo `ricerca` e `meccanica` fissano `maxEffort: low` in `policy.json`. Per le altre classi la policy non limita l'effort: vale quello dichiarato dal profilo dell'agent, e `ESCALATION` serve solo per superare il tetto di modello o l'effort del frontmatter.

Le parole chiave sono in italiano e inglese. Si possono adattare al progetto modificando `policy.json`.

## Modello ed effort effettivi

Il modello effettivo di un subagent è il primo disponibile tra questi: il `model` della chiamata Agent, il frontmatter dell'agent (progetto, `~/.claude/agents` o plugin installato), la variabile `CLAUDE_CODE_SUBAGENT_MODEL`, e infine il `inheritedModel` della policy, che vale `opus`.

Superare il tetto della classe, oppure il modello o l'effort del frontmatter, richiede una riga `ESCALATION:` nei VINCOLI del brief, con il tentativo precedente e la nuova evidenza. Una ricevuta di check ICM fallita per la fase vale come evidenza. Le escalation ripetute richiedono evidenze nuove: senza un fatto diverso dal tentativo precedente, la delega non passa.

## Specialisti e agent generici

`general-purpose` e `claude`, elencati in `genericAgents`, vengono negati quando per la classe esiste uno specialista installato oppure un agent trovato da FSR. Una chiamata senza `subagent_type` è trattata allo stesso modo. Explore del kit gira su Haiku. General-purpose e Plan ereditano `CLAUDE_CODE_SUBAGENT_MODEL`.

Il comando `node .claude/routing/policy.cjs` elenca ogni agent installato con modello, origine e classi ammesse.

## Limiti di scrittura

La policy limita i worker Haiku a due file per delega, e richiede almeno un test mirato:

```json
"writeLimits": {
  "haiku": { "maxFiles": 2, "requireTests": true }
}
```

Il limite si applica al piano di consegna: vedi [[Consegna per diff]].

## Soglie del coordinatore

L'hook `coordinator-budget.cjs` conta le letture e le modifiche dirette del coordinatore nel turno.

| Modalità | Modifiche dirette | File modificati | Letture per turno |
| --- | --- | --- | --- |
| `balanced` | fino a 60 righe | fino a 3 file | 25 |
| `strict` | nessuna | nessuno | 10 |

Le letture si azzerano dopo ogni delega. In `balanced`, una procedura ECC nativa avviata da meno di 30 minuti sospende il conteggio. Restano esenti i percorsi `.icm/`, `.claude/`, `.git/` e `.claude-routing-backups/`, e tutti i file Markdown. Lo stato delle soglie è in `<gitdir>/caronte-routing/`, per sessione, e scade dopo tre giorni.

Quando una soglia viene superata, l'hook nega l'operazione e indica il profilo a cui delegare.

## Flusso nativo ECC

La policy riconosce i comandi che iniziano con `ecc:` come flusso nativo. Per 30 minuti dopo una procedura di questo tipo avviata nel thread principale, il validatore non chiede il brief Caronte alle sotto-deleghe di quel flusso. Le normali approvazioni di Claude Code e gli hook di ECC restano attivi.

## Contesto e turni dei worker

| Sessione | Finestra configurata | Turni massimi |
| --- | ---: | ---: |
| Orchestratore | 200.000 token | non indicato |
| Ricerca Haiku | 100.000 token | 5 |
| Decisione Opus | 100.000 token | 6 |
| Implementazione Haiku | 100.000 token | 8 |
| Implementazione Sonnet | 100.000 token | 12 |

La finestra è una soglia approssimativa di contesto attivo, non un limite di token fatturati. Altre variabili, come `CLAUDE_CODE_AUTO_COMPACT_WINDOW`, possono prevalere sui valori del kit.

## Verifiche sul proprio progetto

Il comando `node .claude/routing/policy.cjs` mostra gli agent installati. Per una lettura completa delle regole vedi il file `policy.json` del progetto. Le classi e le soglie si possono modificare, ma ogni cambiamento va verificato con [[Verifica e test]].
