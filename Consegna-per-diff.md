# Consegna per diff

Una delega che modifica file Git segue una procedura precisa. Il coordinatore prepara il piano, il worker modifica solo i file dichiarati ed esegue solo i test mirati, poi il coordinatore legge il diff reale e controlla la ricevuta. Il testo prodotto dal worker non basta ad accettare il lavoro. La procedura completa è nel file `.claude/routing/CONSEGNA.md`.

## Principi

- Un solo worker scrivibile alla volta nel worktree.
- Il worker non esegue la suite completa.
- Il coordinatore legge il diff e controlla l'esito dei test prima di accettare.
- Una ricevuta mancante, fallita o obsoleta lascia il controllo aperto.
- Il report del worker è un segnale di stato, non una prova.

## Passo 1: piano prima del worker

Il coordinatore elenca con percorsi Git esatti i soli file che il worker può modificare o creare, inclusi i test. Sceglie le verifiche che coprono il comportamento cambiato e assegna un motivo a ogni test. In `inputs` elenca configurazioni o altre dipendenze del test da includere nell'impronta della ricevuta.

```json
{
  "profile": "ecc-tdd-guide",
  "files": ["src/parser.ts", "tests/parser.test.ts"],
  "inputs": ["package.json", "vitest.config.ts"],
  "tests": [
    {
      "runner": "vitest",
      "file": "tests/parser.test.ts",
      "because": "Verifica la conversione del nuovo formato accettato dal parser"
    }
  ]
}
```

Il piano si passa da file temporaneo o da stdin, dalla root del worktree:

```text
node .claude/routing/delivery.cjs plan <file.json>
node .claude/routing/delivery.cjs plan -
```

Il comando salva una baseline del contenuto corrente dei soli file dichiarati, anche se sono già modificati o nuovi. Un indice Git temporaneo mantiene lo staging dell'utente. Il risultato contiene un ID (il `REVIEW_ID`) e il comando di verifica. In `VINCOLI` vanno `CAPABILITY: write`, `REVIEW_ID` e i percorsi.

## Passo 2: criteri espliciti

Se il task ha criteri di accettazione, si aggiungono al piano come:

```json
"criteria": [{"id": "c1", "description": "..."}]
```

Il worker restituisce per ciascun criterio uno stato (`soddisfatto`, `non soddisfatto` o `non verificato`), una prova osservabile e il vincolo ancora aperto. La review espone i criteri uno per uno. Un criterio senza prova, o con stato non soddisfatto, impedisce l'accettazione.

## Passo 3: esecuzione del worker

Il worker esegue soltanto:

```text
node .claude/routing/delivery.cjs check <id>
```

Per il TDD il comando mirato si ripete prima e dopo il fix. Le chiamate dirette a Bash e PowerShell del subagent vengono bloccate fuori da quel comando, e il perimetro dei file è applicato dal hook `enforce-worker.cjs`. I profili in sola lettura usano Read, Grep e Glob.

## Runner supportati

| Runner | Destinazione esplicita |
| --- | --- |
| `node` | `file` di test JavaScript |
| `vitest`, `jest` | `file` di test, con il runner installato nel `node_modules` della root |
| `pytest` | `file` Python, con pytest disponibile nell'interprete corrente |
| `dotnet` | `file` del progetto di test e `selector` con nome pienamente qualificato, tramite filtro VSTest |
| `maven` | `file` del POM del modulo e `selector` nella forma `Classe#metodo` |
| `gradle` | `file` wrapper e `task` preciso come `:modulo:test`, più `selector` |

Per Node, Vitest, Jest e pytest si aggiunge `selector` quando solo alcuni test del file sono impattati. Per pytest il selettore è il nodo del test, per esempio `TestParser::test_case`. Un singolo file basta se tutti i test del file sono pertinenti.

`tests: []` e `noTestsReason` si indicano solo quando manca una verifica applicativa pertinente. Per un runner non supportato, il coordinatore può eseguire direttamente le verifiche mirate. Le configurazioni personalizzate e gli script di build possono ampliare il comportamento di un runner, quindi il coordinatore le verifica prima di approvare il piano.

## Passo 4: handoff del worker

Il coordinatore registra il resoconto del worker prima della review:

```text
node .claude/routing/delivery.cjs handoff <id> <file.json>
```

## Passo 5: review

```text
node .claude/routing/delivery.cjs review <id>
```

Il comando confronta due alberi Git, gestendo codice già sporco, file nuovi e cancellazioni nel perimetro. Produce un file `review.diff` e un riepilogo JSON. Il coordinatore:

1. apre `review.diff` e legge tutti gli hunk pertinenti, inclusi quelli dei test;
2. controlla che le asserzioni dimostrino il comportamento richiesto;
3. controlla la ricevuta e il riepilogo: diff presente o vuoto, esito di ogni test mirato, freschezza e prossimo controllo;
4. se un log è conservato su disco, apre il percorso indicato dalla ricevuta.

Nel riepilogo, `pass` riguarda i file e gli input dichiarati. `stale` indica che qualcosa è cambiato dopo i test. `suite: not-run` indica che il comando di review non esegue la suite. Per un test mirato in stato `fail` o `not-run` va risolto e ripetuto prima di accettare.

`review` chiude il piano attivo anche se il worker si è fermato prima di finire. Per un'altra modifica serve un nuovo piano. Diff e log restano nei metadati Git sotto `claude-routing-work`.

## Passo 6: suite completa e ICM

Solo l'orchestratore avvia la suite completa, dopo la revisione. Se la fase usa ICM, l'orchestratore esegue il check della fase e salva l'handoff con i riferimenti necessari. Vedi [[Fasi ICM]].

## Ricevute obsolete

Un passaggio `pass` dimostra che il comando scelto è terminato con successo sugli input dichiarati. Non dimostra che i test coprano tutti i requisiti. Se un input cambia dopo il test, la ricevuta diventa obsoleta. Anche l'autoformattazione di ECC può modificare i file dopo una verifica: in quel caso la ricevuta va rigenerata prima di accettare la consegna.

## Consegna in chat

Il coordinatore apre con l'effetto concreto, poi indica i file del diff letto, l'esito dei test mirati e separatamente l'esito della suite completa o «non eseguita». Esempio di formato:

> **Corretto l'import CSV.** Se manca `Note`, l'import prosegue con il campo vuoto.
>
> **Diff Git verificato.** `CsvImporter.cs` e `CsvImporterTests.cs`.
>
> **Verifiche.** Tre test mirati passati. Suite completa non eseguita.
>
> **Stato.** Modifica in locale. Nessuna migrazione necessaria.

Vedi [[Validazione dei brief]] per il formato della delega e [[Routing dei modelli]] per le classi.
