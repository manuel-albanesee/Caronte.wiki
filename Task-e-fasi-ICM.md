# Task e fasi ICM

Gli hook nativi `TaskCreated` e `TaskCompleted` di Claude Code collegano la barra dei task della sidebar alle fasi ICM: un task completato corrisponde a una fase con ricevuta di check valida.

## Convenzione

Un task per fase ICM. Il titolo o la descrizione del task contiene il marcatore:

```text
[ICM:<percorso run.json>/<id fase>]
```

Esempio: `Fase a [ICM:.icm/task/run.json/a]`.

## Comportamento dell'hook

L'hook è `.claude/hooks/icm-task.cjs`, registrato senza matcher in `.claude/settings.routing.example.json`.

| Evento | Condizione | Esito |
|---|---|---|
| TaskCreated | il marcatore punta a un run o a una fase inesistenti | bloccato (exit 2, motivo su stderr) |
| TaskCompleted | la fase non ha una ricevuta `pass` valida, o input e output sono cambiati dopo il check | bloccato (exit 2, motivo su stderr) |
| entrambi | nessun marcatore | consentito |
| entrambi | errore interno di lettura (stdin, manifest non valido, percorso fuori progetto) | consentito (fail-open) |

Note:
- Un manifest non trovato o una fase sconosciuta in `TaskCompleted` sono trattati come errore di lettura e consentiti; il blocco su run o fase inesistenti vale solo in creazione.
- La validità usa `valid()` di `.claude/routing/icm.cjs`: ricevuta `.state-<runId>/<fase>.json` con stato `pass`, firma coerente e dipendenze valide.
- L'hook non può modificare il task.

## Regola operativa

Un task per fase ICM; segnalalo `completed` solo dopo `check` con ricevuta valida. La stessa regola è in `CLAUDE.md`.

## Non verificato

- Se i tool task sono attivi su Sonnet 5.5 (potrebbe servire `CLAUDE_CODE_ENABLE_TODO_TOOLS=1`).
- Un avvio reale di Claude Code con i due hook: i test li invocano con input simulato.

## Collaudo

```text
node --test tests/routing.test.cjs tests/icm-task.test.cjs
```
