# Validazione dei brief

Ogni delega del coordinatore porta un brief con sei sezioni. Il hook `validate-agent-brief.cjs`, collegato a PreToolUse su Agent e Task, controlla il brief prima che il subagent parta. Se il brief non supera il controllo, la delega viene negata con il motivo e l'elenco dei campi richiesti. Vedi [[Hook di riferimento]] per l'evento e il matcher.

## Le sei sezioni

Ogni sezione è un'etichetta maiuscola seguita da due punti a inizio riga. Le sezioni devono comparire una sola volta e nell'ordine indicato.

1. `OBIETTIVO:` il lavoro circoscritto da svolgere.
2. `INPUT:` percorsi e sezioni pertinenti, più i metadati elencati sotto.
3. `FATTI:` decisioni, evidenze con fonte e informazioni presenti solo in chat. Le ipotesi vanno distinte dai fatti.
4. `VINCOLI:` perimetro, cose da preservare e metadati di scrittura e routing.
5. `USCITA:` ciò che il worker deve restituire, per esempio il diff sul disco, l'esito e i riferimenti essenziali.
6. `VERIFICA:` il comando o il criterio con cui l'esito viene accettato.

Il primo campo deve essere `OBIETTIVO:`. Qualsiasi testo prima di esso viene rifiutato.

## Regole di completezza

- Un campo vuoto viene rifiutato.
- Un campo duplicato o fuori ordine viene rifiutato.
- Non sono ammessi i valori segnaposto comuni, per esempio `todo`, `tbd`, `n/a`, `da definire`, `...`, un punto interrogativo da solo, o un valore racchiuso tra parentesi angolari o graffe.
- `nessuno` è ammesso solo per `INPUT`, `FATTI` e `VINCOLI`. Non è ammesso per `OBIETTIVO`, `USCITA` o `VERIFICA`.
- Un blocco di codice non chiuso viene rifiutato.
- Le etichette dentro un blocco di codice chiuso sono dati letterali e non attivano metadati.

Il validatore non può provare che i fatti siano veri o sufficienti. Il controllo del contenuto resta al coordinatore, che lo verifica nel proprio turno.

## Metadati in INPUT

I metadati stanno in `INPUT`, su righe proprie e fuori dai blocchi di codice.

| Metadato | Significato |
| --- | --- |
| `INPUT_FILES` | Array JSON di percorsi relativi al progetto. Il validatore controlla che esistano sul filesystem. Non elencare output ancora da creare. |
| `ICM_RUN` | Percorso del manifest `run.json` della fase. Va usato insieme a `ICM_STAGE`. |
| `ICM_STAGE` | Identificativo della fase. Il gate della fase viene eseguito prima dell'avvio. |
| `ECC_QUERY` | Da tre a sei parole chiave in inglese per la ricerca nell'indice FastSkillRetrieval. |
| `ECC_TOOLS` | Array JSON con i nomi degli strumenti FSR pertinenti, anche agent o comandi ECC. |
| `FSR_SKIP` | Motivo dell'esclusione di strumenti trovati da FSR, di almeno 20 caratteri. |
| `ICM_SKIP` | Non è ammesso: ogni delega di scrittura appartiene a una fase ICM. |

Esempio di sezione INPUT, con i metadati su righe proprie:

```text
INPUT: consulta soltanto il contratto e i riferimenti indicati.
INPUT_FILES: [".icm/mapping/01_analisi/CONTEXT.md"]
ICM_RUN: .icm/mapping/run.json
ICM_STAGE: 01_analisi
ECC_QUERY: code review typescript
ECC_TOOLS: ["ecc-code-reviewer"]
```

Nell'esempio il valore di `ECC_TOOLS` è solo illustrativo: nel progetto va scelto tra gli strumenti che FSR trova davvero.

## Regole di FastSkillRetrieval

Ogni brief porta `ECC_QUERY` ed `ECC_TOOLS`. Se la ricerca trova strumenti pertinenti, `ECC_TOOLS` deve includerne almeno uno, salvo `FSR_SKIP` con un motivo concreto. Se l'indice manca o non è leggibile, la delega viene respinta con il motivo `fsr_index`. Il worker usa per primi gli strumenti elencati in `ECC_TOOLS`.

## Metadati in VINCOLI

Nella sezione `VINCOLI` possono comparire questi metadati:

- `CAPABILITY: write` per una delega che modifica file.
- `REVIEW_ID: <id>` con l'identificativo del piano creato da `delivery.cjs plan`.
- `ROUTING: <classe>` con la classe di lavoro della policy.
- `ESCALATION: <tentativo precedente e nuova evidenza>` quando si supera un tetto della classe.

Un profilo di sviluppo richiede `CAPABILITY: write` e un `REVIEW_ID`. Un profilo di sola lettura non può ricevere una delega di scrittura. Una delega di scrittura richiede entrambi i valori e un piano valido. Vedi [[Consegna per diff]].

## Controlli successivi

Dopo il controllo del formato, il validatore verifica in ordine: la policy di routing, il modello e l'effort, la classe, lo specialista ammesso, il limite di file per i worker Haiku, il gate della fase ICM e il piano di scrittura. Il dettaglio delle classi è in [[Routing dei modelli]].

## Esempio di brief completo

```text
OBIETTIVO: correggere il calcolo del totale dopo lo sconto.
INPUT: src/cart.js e il test dedicato.
INPUT_FILES: ["src/cart.js", "tests/cart.test.cjs"]
FATTI: il bug riguarda solo lo sconto percentuale, come da test rosso.
VINCOLI: modifica solo src/cart.js; preserva l'API pubblica.
CAPABILITY: write
REVIEW_ID: <id restituito da delivery.cjs plan>
ROUTING: regressione
USCITA: diff sul disco, esito del test mirato e riferimenti essenziali.
VERIFICA: node --test tests/cart.test.cjs; fermati al pass o al blocco motivato.
```

Nell'esempio il valore di `REVIEW_ID` va sostituito con l'identificativo reale restituito dal piano.

## Limiti

- Il validatore non sceglie il modello al posto del coordinatore.
- Il validatore non rileva una fase ICM omessa intenzionalmente dal mandato.
- L'evento SubagentStart aggiunge solo un promemoria del protocollo e non valida il prompt prima dell'avvio.
- Le chiamate fatte da fork manuali o da skill di terze parti non passano da questo controllo.
