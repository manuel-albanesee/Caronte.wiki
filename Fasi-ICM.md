# Fasi ICM

Un lavoro con più fasi dipendenti si descrive con un manifest JSON. Ogni fase ha un contratto, input, output, dipendenze e un controllo di verifica. Caronte registra le ricevute e permette di riprendere il lavoro in una nuova sessione, ripartendo dal primo punto che richiede ancora lavoro. La procedura completa è in `.claude/routing/ICM.md`. Per il collegamento con la barra dei task vedi [[Task e fasi ICM]].

## Quando usarle

Il manifest serve per un lavoro con fasi dipendenti e verificabili, o per un processo ricorrente. Per un lavoro singolo basta un handoff minimo. Non serve un subagent per ogni microfase.

## Manifest

Esempio di manifest, da adattare al progetto prima dell'uso. Il modello illustra la struttura e non è una pipeline pronta.

```json
{
  "version": 1,
  "runId": "mapping-001",
  "stages": [
    {
      "id": "01_analisi",
      "contract": ".icm/mapping/01_analisi/CONTEXT.md",
      "inputs": [".icm/mapping/snapshot/mapping.js", "tests/check-analysis.cjs"],
      "outputs": [".icm/mapping/01_analisi/output/mapping-001/handoff.md"],
      "dependsOn": [],
      "profile": "ricerca-haiku",
      "class": "ricerca",
      "verify": {"command": "node", "args": ["tests/check-analysis.cjs"], "timeoutMs": 120000}
    },
    {
      "id": "02_fix",
      "contract": ".icm/mapping/02_fix/CONTEXT.md",
      "inputs": [".icm/mapping/01_analisi/output/mapping-001/handoff.md", "tests/mapping.test.cjs"],
      "outputs": ["src/mapping.js", ".icm/mapping/02_fix/output/mapping-001/handoff.md"],
      "dependsOn": ["01_analisi"],
      "profile": "ecc-tdd-guide",
      "class": "regressione",
      "verify": {"command": "node", "args": ["--test", "tests/mapping.test.cjs"], "timeoutMs": 120000}
    }
  ]
}
```

Significato dei campi:

- `version` e `runId`: versione del formato e identificativo del run.
- `objective`: facoltativo, a livello di manifest o di fase. Serve a rendere lo status più leggibile. Status non inventa obiettivi assenti.
- `id`: identificativo della fase, usato da `dependsOn` e dai comandi.
- `contract`: file del contratto della fase. Gli input devono esistere.
- `inputs` e `outputs`: file letti e prodotti dalla fase. Il file del piano di scrittura deve stare tra gli output.
- `dependsOn`: fasi che devono avere una ricevuta valida prima di questa.
- `profile` e `class`: facoltativi. `profile` assegna il worker della fase e il validatore respinge un subagent diverso. `class` è la classe di routing, usata quando il brief non indica `ROUTING`.
- `verify`: comando e argomenti del controllo, con timeout in millisecondi.

## Regole di progetto

Percorsi nel manifest e nel brief sono relativi alla root del progetto. I comandi si eseguono dalla root. Gli input e gli output devono essere file, non glob o directory.

Una fase non deve modificare gli input di una fase precedente che resta prerequisito valido. Se una fase successiva modifica un file usato in precedenza, l'analisi precedente va invalidata oppure va usato uno snapshot immutabile di quel file, dichiarato negli input. Nei workflow di sviluppo conviene separare input e output. Evita input e output coincidenti nella stessa fase se il verificatore li modifica.

Nei manifest `command` deve essere un eseguibile, per esempio `node`, `dotnet` o `python`, non una stringa con argomenti. Su Windows non usare pipe o `&&` negli args. Per uno script npm usa `node` con il percorso del file JavaScript.

I manifest sono configurazione attendibile: `check` esegue il comando dichiarato con i permessi del processo. Il controllo non è una sandbox.

## Comandi

Dalla root del progetto:

```text
node .claude/routing/icm.cjs status .icm/mapping/run.json
node .claude/routing/icm.cjs gate .icm/mapping/run.json 01_analisi
node .claude/routing/icm.cjs check .icm/mapping/run.json 01_analisi
```

| Comando | Effetto |
| --- | --- |
| `status` | Mostra obiettivo, ultima ricevuta valida, prima fase non valida, input cambiati e prossimo passo. |
| `gate` | Verifica che contratto e input esistano e che tutte le dipendenze abbiano una ricevuta `pass` attuale. Non richiede l'output della fase da avviare. |
| `check` | Invalida il vecchio pass, esegue il verificatore senza shell, registra log e hash di input e output. |

## Status

`status` indica le fasi con risultati mancanti, falliti o obsoleti, e distingue una fase mai verificata da un pass obsoleto o fallito. Quando la ricevuta conserva le impronte per file, mostra anche quali input sono cambiati. L'attribuzione della modifica resta «non disponibile»: gli hash non dimostrano chi ha modificato un file. Manifest e ricevute precedenti senza impronte per file mostrano il cambiamento come non disponibile.

Alla ripresa lo status mostra l'obiettivo, l'ultima evidenza valida, ciò che è cambiato e il prossimo passo. Se un dato manca, la risposta lo dichiara.

## Gate

Il gate si esegue prima di avviare una fase. Il comando blocca la fase se contratto o input mancano, oppure se una dipendenza non ha un pass attuale. Con `ICM_RUN` e `ICM_STAGE` nel brief, il gate viene eseguito automaticamente dal validatore prima di Agent.

## Check

Il check va eseguito dopo aver letto il diff e la ricevuta dei test del worker. Il comando rifiuta input cambiati durante il controllo e output mancanti. Se il verificatore fallisce, un vecchio pass non sopravvive. Un pass prova l'esito del comando, non la completezza della specifica né la qualità di un test debole.

## Ricevute e file di stato

Le ricevute stanno in una cartella `.state-<runId>/` accanto al manifest, insieme ai file `<fase>-check.md` e ai log. Il file della ricevuta di una fase è `<fase>.json`, con stato `pass` e firma coerente. Gli handoff restano nelle cartelle di output delle fasi. Questo è un adattamento esplicito della collocazione ICM originaria: esiste una sola ricevuta canonica per fase e run.

Modifiche a contratto, input, output o configurazione della fase invalidano la ricevuta della fase e quelle delle fasi dipendenti. Il contenuto dei file elencati viene letto localmente e non viene inviato al modello. Variabili d'ambiente, servizi remoti e file non dichiarati non vengono osservati automaticamente.

## Lock

Una sola verifica per run alla volta. Se il processo termina in modo forzato può restare un file `.lock`. Dopo aver verificato che nessun check sia attivo, il file va rimosso e il controllo riesguito. I worker non devono condividere gli stessi output in scrittura.

## Compattazione

Il hook PreCompact chiede al riepilogo di conservare il percorso del manifest e l'ultima fase verificata. Dopo una compattazione conviene rileggere lo stato dal manifest con `status`, senza fidarsi della memoria della conversazione.

## Controllo dei link

Per controllare i collegamenti nascosti sotto `.icm` si passa esplicitamente la cartella allo script originale, che altrimenti ignora le sottocartelle nascoste:

```text
python .claude/skills/icm-architect/scripts/links.py .icm
```

Lo script originale di ICM non è stato modificato.

## Brief per una fase

Nella sezione INPUT di una delega ICM:

```text
INPUT: consulta soltanto il contratto e i riferimenti indicati.
INPUT_FILES: [".icm/mapping/01_analisi/CONTEXT.md"]
ICM_RUN: .icm/mapping/run.json
ICM_STAGE: 01_analisi
```

`ICM_RUN` e `ICM_STAGE` vanno dichiarati insieme. Ogni delega di scrittura senza questi metadati viene respinta, e `ICM_SKIP` non è ammesso. Vedi [[Validazione dei brief]].

## Limiti

Il validatore non può rilevare una fase ICM omessa intenzionalmente dal mandato. Il lavoro svolto direttamente nel thread segue i comandi della procedura: non esiste un blocco globale su ogni scrittura. Cambiare il contratto non svuota la cronologia della sessione. Per riprese lunghe conviene salvare un handoff e ricostruire dai file.
