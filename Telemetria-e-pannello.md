# Telemetria e pannello

Questa pagina riassume [TELEMETRY.md](https://github.com/manuel-albanesee/Caronte/blob/main/TELEMETRY.md) e la parte del pannello descritta nella [guida utente](https://github.com/manuel-albanesee/Caronte/blob/main/GUIDA.md#pannello-subagent-in-claude-code). La telemetria è locale: non esiste un server di raccolta né un esportatore di rete.

## Attivazione

La raccolta locale parte per impostazione predefinita al primo avvio o alla prima ripresa di Claude Code con Caronte in un worktree Git. Claude Code mostra un avviso quando la raccolta è attiva. La scelta sopravvive ai riavvii e agli aggiornamenti.

Comandi slash nel worktree:

- `/caronte-telemetry-off`: ferma la raccolta per il worktree corrente.
- `/caronte-telemetry-on`: la riattiva.

Comandi da terminale nella root del progetto:

```sh
node .claude/routing/telemetry.cjs on
node .claude/routing/telemetry.cjs off
node .claude/routing/telemetry.cjs status
node .claude/routing/telemetry.cjs report 7
node .claude/routing/telemetry.cjs dashboard
node .claude/routing/telemetry.cjs purge
```

- `off` lascia disponibili i dati esistenti.
- `purge` disattiva la telemetria ed elimina i file degli eventi e la dashboard generata.
- `report` accetta da 1 a 30 giorni.

L'impostazione del worktree in cui una sessione parte vale anche per i subagent di quella sessione, compresi quelli con worktree Git separati. Sessioni avviate in modo indipendente usano l'impostazione del proprio worktree.

## Dove stanno i dati

Gli eventi sono nella cartella `caronte-telemetry/` nella directory dei metadati Git del worktree. Il collector conserva al massimo 2 MiB per giorno UTC e ripulisce i giorni più vecchi della finestra di 30 giorni durante la raccolta, il report o un cambio di modalità. Un worktree inattivo non ha un processo di pulizia in background.

Il comando `dashboard` stampa il percorso di un file HTML nei metadati Git del worktree. Il file si apre nel browser, mostra le viste a 7 e 30 giorni, include solo aggregati e funziona offline. Dopo nuove sessioni conviene rieseguire il comando per aggiornare lo snapshot.

## Cosa viene raccolto

| Fonte | Campi conservati |
| --- | --- |
| Hook di Caronte e di Claude Code sui tool | Orario, tipo di tool, esito, codice di motivo predefinito, ruolo dell'agent del kit e impronte con chiave locale del worktree. Gli input dei tool sono usati in memoria solo per le impronte. |
| Filtro dell'output di test e build | Conteggi in byte UTF-8 dell'output originale e della sostituzione, e numero di righe omesse. |
| Verifiche di consegna | Esito, durata, numero di controlli mirati, impronte con chiave del piano e dell'albero degli input. Una review conta solo quando un piano attivo ha cambiato file. Una ricevuta positiva non prova che la review sia stata accettata. |
| Uso registrato nel transcript | Dopo la fine di sessione o subagent, una scansione limitata legge la coda del transcript e ricava modello, input, output, letture dalla cache e scritture in cache dei messaggi dell'assistente. Gli ID dei messaggi sono deduplicati. |
| Letture di testo dopo modifiche | La scansione correla gli allegati di modifica compatibili e le letture riuscite. Si conservano solo orari, identificativi con chiave, categorie, numero di righe e byte UTF-8. |

Il collector non conserva prompt, codice, percorsi dei file, credenziali, comandi shell, output dei tool, transcript grezzi o identificativi di account. Le impronte sono pseudonime, non anonime. La telemetria di Caronte non cambia le impostazioni di telemetria di Claude Code. I controlli sugli aggiornamenti GitHub già presenti in Caronte sono una funzione separata.

## Filtro dell'output di test e build

Il hook `PostToolUse` accorcia l'output verboso di comandi standalone di test e build, sia in Bash sia nelle risposte PowerShell compatibili. Il filtro considera uno stdout di almeno 8 KiB e restituisce una sostituzione solo se rimuove almeno 2 KiB. Conserva l'inizio e la fine del log, gli avvisi riconosciuti con le righe attorno, i riepiloghi, lo stderr e i campi di stato. Ogni blocco omesso ha un marcatore visibile.

Il filtro non tocca:

- i risultati con un `persistedOutputPath` fornito da Claude Code, che resta il percorso di recupero;
- le esecuzioni fallite;
- i formati strutturati come TAP o JSON;
- i task in background;
- i risultati già salvati in un file.

Per recuperare l'output originale, usa `rtk proxy <comando>` se RTK è disponibile, oppure reindirizza l'output in un file di log e leggi quello. Il filtro gira dopo RTK e funziona anche con la telemetria disattivata. Per disattivarlo in un progetto imposta `"CARONTE_FILTER_BUILD_OUTPUT": "0"` nell'oggetto `env` di `.claude/settings.local.json` e avvia una nuova sessione.

## Come leggere il report

- **fileContext**: registra un episodio di modifica per file e turno, quando Claude logga un allegato di modifica compatibile o due letture successive non concordano. Conta le letture di testo riuscite fino al turno successivo o a una modifica osservata.
- **Copertura del contesto file**: limitata agli ultimi 8 MiB di ogni transcript compatibile alla chiusura della sessione o del subagent. Uno zero va letto insieme ai conteggi di copertura.
- **outputFilter**: somma le chiamate filtrate, i byte di stdout prima e dopo la sostituzione e le righe omesse. Il dato misura i byte tolti dal risultato del tool, ma la telemetria nativa di Claude Code può riportare la dimensione originale.
- **Candidati di riprova**: chiamate distinte nella stessa sessione e attore, con la stessa impronta di operazione e lo stesso motivo di fallimento entro 15 minuti. Una modifica o scrittura riuscita apre una nuova finestra. Sono indizi da rivedere, non sprechi provati.
- **Copertura dell'uso**: confronta le sessioni osservate con quelle per cui il collector ha trovato uso registrato compatibile. Un campo mancante resta `null`, non zero.
- **Conteggi d'uso**: descrivono le chiamate API registrate. Non sono cifre di fatturazione né una stima dei token sprecati. Per misurare una differenza servono due sessioni con lo stesso comando, modello, contesto iniziale, condizioni di cache e impostazioni RTK, cambiando solo il filtro.
- Il risultato ordinario del test di un worker è riportato come controllo mirato. Rieseguire un controllo dopo una modifica fa parte del normale flusso di consegna.

## Pannello subagent

Il pannello è una barra laterale dentro Claude Code. Si carica con il progetto e si apre da solo quando il terminale ha abbastanza spazio. Avvia `claude` dalla root di un worktree attendibile con Caronte installato.

- `/tui fullscreen` mostra la barra a destra. `/caronte-panel` la attiva o disattiva, anche nei terminali stretti.
- Il pannello dedica il 20% dell'altezza al logo e al link GitHub, il 60% all'attività dei subagent in corso e conclusa, e il 20% ai totali di progetto.
- **↑** e **↓**, oppure `/caronte-panel prev` e `/caronte-panel next`, scorrono i dettagli dei subagent e i checkpoint.
- **ASCII**, oppure `/caronte-panel ascii`, apre l'artwork originale. Con **←** e **→** si scorrono le colonne. Seleziona **Subagent** per tornare al pannello.

Per disattivarlo nei prossimi avvii del progetto esegui dalla root `claude plugin disable caronte-panel@skills-dir --scope local`. Per riattivarlo usa `claude plugin enable caronte-panel@skills-dir --scope local`.

| Dato | Come leggerlo |
| --- | --- |
| Stato e attività | Stato nativo dell'agente, descrizione della delega e strumento in esecuzione quando disponibile. |
| In / Out | Token di input senza cache e token generati, dai contatori di Claude Code per l'agente. |
| Cache ↓ / ↑ | Token letti dalla cache e token scritti in cache durante le richieste dell'agente. |
| Avanzamento | Checkpoint del piano Caronte: assegnazione, test mirati se previsti, revisione del diff. Se la revisione trova test obsoleti, il relativo checkpoint torna incompleto. |

Un trattino indica che Claude Code non ha ancora fornito contatori, oppure che il pannello non ha osservato un piano misurabile. Il 100% indica il completamento dei checkpoint previsti. Il pannello aggiorna la vista in memoria, senza chiamate al modello e senza nuove registrazioni nel dashboard locale.

Le schede delle deleghe sono salvate localmente in `.git/caronte-sidebar/` del repository principale, condivisa dai worktree collegati. Questo storico è distinto dalla telemetria del dashboard.

Vedi [[Hook di riferimento]] per gli hook che alimentano la raccolta e [[Verifica e test]] per la prova della telemetria.
