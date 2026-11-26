# Task e fasi ICM

Gli hook nativi `TaskCreated` e `TaskCompleted` di Claude Code collegano la barra dei task della sidebar alle fasi ICM. Un task corrisponde a una fase, e risulta completato solo quando la fase ha una ricevuta di check valida. Per il funzionamento delle fasi vedi [[Fasi ICM]].

## Convenzione

Un task per fase ICM. Il titolo o la descrizione del task contiene il marcatore:

```text
[ICM:<percorso run.json>/<id fase>]
```

Esempio di titolo: `Fase a [ICM:.icm/task/run.json/a]`. In questo esempio il manifest è `.icm/task/run.json` e la fase ha id `a`. Il marcatore deve seguire la forma indicata: il percorso del manifest, una barra e l'identificativo della fase, racchiuso tra parentesi quadre con il prefisso `ICM:`.

L'identificativo della fase contiene solo lettere, cifre, trattini e underscore. Il percorso può contenere spazi e caratteri Unicode.

## L'hook

L'hook è `.claude/hooks/icm-task.cjs`. Il file `.claude/settings.routing.example.json` lo registra per gli eventi `TaskCreated` e `TaskCompleted`, senza matcher. Il timeout dell'hook è di 10 secondi.

| Evento | Condizione | Esito |
| --- | --- | --- |
| TaskCreated | il marcatore punta a un run o a una fase inesistenti | bloccato (exit 2, motivo su stderr) |
| TaskCompleted | la fase non ha una ricevuta `pass` valida, oppure input e output sono cambiati dopo il check | bloccato (exit 2, motivo su stderr) |
| entrambi | nessun marcatore | consentito |
| entrambi | errore interno di lettura (stdin, manifest non valido, percorso fuori dal progetto) | consentito (fail-open) |

Note operative:

- In `TaskCompleted` un manifest non trovato o una fase sconosciuta sono trattati come errore di lettura e vengono consentiti. Il blocco per run o fase inesistenti vale solo alla creazione.
- La validità usa la funzione `valid()` di `.claude/routing/icm.cjs`. La ricevuta sta in `.state-<runId>/<fase>.json`, con stato `pass`, firma coerente e dipendenze valide.
- L'hook non può modificare il task.

## Regola operativa

Un task per fase ICM. Il task si segna come completato solo dopo il `check` della fase, quando la ricevuta è valida. La stessa regola è riportata nel blocco di `CLAUDE.md` del progetto.

## Ripresa

Quando si riprende un run, il primo passo è `status` sul manifest. Lo stato indica quali fasi hanno ricevute valide e quale fase richiede ancora lavoro. I task già completati restano coerenti solo se le loro ricevute sono ancora valide: una modifica a un input la rende obsoleta, e il completamento del task non sarebbe più sostenuto dalla ricevuta.

## Collaudo

Il meccanismo si prova con i test inclusi nel kit:

```text
node --test tests/routing.test.cjs tests/icm-task.test.cjs
```

Per una prova sul proprio repository: interrompi una fase, riapri Claude Code ed esegui `status`. Poi cambia un input e verifica che la fase e le sue dipendenze risultino non valide.

## Non verificato

Le fonti indicano due punti ancora da confermare:

- Se i tool dei task sono attivi con Sonnet 5.5. Potrebbe servire la variabile `CLAUDE_CODE_ENABLE_TODO_TOOLS=1`.
- Un avvio reale di Claude Code con i due hook. I test li invocano con input simulato.

## Limiti

- Il marcatore funziona solo nel titolo o nella descrizione del task.
- Un task senza marcatore non è controllato dall'hook.
- Un errore interno di lettura consente il task: il controllo è fail-open per scelta.
- L'hook verifica la ricevuta registrata, non la qualità della specifica. Vedi [[Verifica e test]] per i limiti dei controlli.

Per la lista completa degli hook del kit vedi [[Hook di riferimento]].
