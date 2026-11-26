# Verifica e test

Questa pagina riassume [VERIFICA.md](https://github.com/manuel-albanesee/Caronte/blob/main/VERIFICA.md), il registro della verifica della versione 2.4.0. Descrive ciò che è stato provato, dove, e cosa resta da provare nel proprio ambiente. Non è una garanzia del comportamento del modello.

## Ambiente della prova

La prova documentata è stata eseguita su Linux con Node v24.22.3, Claude Code 2.1.327, il modulo GateGuard di ECC alla revisione indicata nel registro e RTK 1.2.0. Una API locale ha fornito risposte pilotabili. L'installazione e le chiamate agli hook hanno usato binari reali. Il percorso nativo Windows con Git Bash e PowerShell non è stato ancora provato, e la prova comportamentale con sviluppatori resta da svolgere.

## Comandi di test

```text
node --test tests/*.test.cjs
node --test tests/routing.test.cjs
node --test tests/routing.test.cjs tests/telemetry.test.cjs
node --test tests/routing.test.cjs tests/icm-task.test.cjs
```

I test inclusi esercitano parser, metadati, hook tramite stdin, invalidazione delle dipendenze, log, esiti falliti, timeout, ripresa in un nuovo processo e installer. Le fonti citano conteggi diversi a seconda della suite o della data, quindi conviene rieseguire il comando per avere il numero attuale.

## Esiti registrati

- Suite completa: tutti i test superati su Linux con Node 22.13.1 e 24.22.3. Il registro riporta 70 test in quella esecuzione.
- Suite aggiornata del filtro di log: 67 test superati su Linux con Node 22.13.1 e 24.22.3.
- Esecuzione dei test di routing e telemetria: 63 test automatici superati, senza fallimenti.

I numeri 70, 67 e 63 appartengono a esecuzioni diverse in date diverse: la suite è cresciuta, quindi non sono il totale attuale. Ultima esecuzione completa (`node --test tests/*.test.cjs`, Windows, Node 25.8.0): 141 test, 137 superati, 0 falliti, 4 saltati. La CI della PR #7 ha superato gli stessi test su ubuntu e windows con Node 22 e 24. Il conteggio cambia a ogni nuovo test: per il valore corrente esegui il comando.
- Installazione da CLI: `--verify` prima e dopo il setup, `--dry-run` senza scritture, regole preesistenti conservate e seconda installazione senza modifiche. RTK è stato simulato nella prova.
- Migrazione da 2.3.2 a 2.4.0 verificata anche con un file di settings precedente in CRLF.

## Integrazione con Claude Code

Il registro descrive una prova con il binario ufficiale di Claude Code 2.1.327 su Linux e una API Anthropic simulata. Una nuova sessione ha caricato `CLAUDE.md`, ha negato un brief incompleto, ha avviato `ecc-tdd-guide`, ha bloccato `npm test` nel worker ed eseguito il comando di test mirato autorizzato. La prova verifica il collegamento degli hook, dei profili e del runner con la CLI.

## Riletture e dashboard

Una sessione di Claude Code ha letto un file, ha ricevuto una modifica di una riga da un processo esterno e ha riletto prima un intervallo, poi il file intero. Il confronto ha rilevato un episodio e due riletture. I casi con avviso nativo sono coperti da fixture del transcript. Il layout del dashboard è stato controllato su desktop e mobile in Chromium, con il selettore di periodo senza richieste di rete.

## Filtro dei log di test e build

Con il filtro attivo, lo stdout di una build sintetica è passato da 11.319 a 1.601 byte, e il risultato inviato all'API conteneva l'avviso e il riepilogo della build. Con il filtro disattivato lo stdout è stato trasmesso integralmente. I conteggi di token dell'API simulata sono sintetici.

## Ripresa ICM su progetto sintetico

Un agente senza la cronologia di sviluppo del kit ha seguito la procedura per creare due fasi reali con script e test locali. Ha fermato il primo processo dopo la prima fase, e un processo nuovo ha ricostruito lo stato e ha completato solo la seconda. Alterando il totale dell'output, il verificatore è fallito e il precedente pass è stato invalidato. Aggiungendo un nome all'input, lo status ha indicato la prima fase obsoleta e la seconda invalida per dipendenza. Il controllo dei link sotto `.icm` ha verificato 14 riferimenti senza errori.

Questa è una prova della procedura e del runtime locale, non una misura delle prestazioni di Claude né un benchmark di token.

## Limiti dichiarati

- Il collaudo CLI usa risposte del modello pilotate e un RTK simulato.
- Restano da verificare la scelta spontanea dei profili, il comportamento del modello autenticato, WinGet su Windows e la compressione del traffico con Headroom.
- Una ricevuta `pass` dimostra che il comando scelto è terminato con successo sugli input dichiarati. Non dimostra che i test coprano tutti i requisiti.
- Lo stato su disco non è protetto da un agente autorizzato a modificarlo, e non è una misura contro un attore ostile.
- Non sono previsti agenti concorrenti che modifichino lo stesso run.
- Nessuna percentuale di riduzione di token o costo è dichiarata.

## Controlli da fare nel proprio ambiente

La guida utente elenca cinque controlli per l'uso reale:

1. Eseguire `/indaga` con una richiesta normale e osservare Agent, il modello scelto e il mandato generato.
2. Chiedere un Agent di prova con un campo mancante: deve essere respinto. Con un brief completo deve partire.
3. Eseguire una piccola modifica con test e controllare diff ed esito reale del worker.
4. Per un run ICM, approvare la prima fase, cambiare un input e verificare che la successiva sia bloccata. Riavviare Claude Code e ricostruire lo stato con `status`.
5. Confrontare task equivalenti con la propria baseline, contando anche retry, subagent e cache. Nessuna percentuale di risparmio è ancora dimostrata.

Per il meccanismo dei task collegati alle fasi vedi [[Task e fasi ICM]]. Per la telemetria e il report vedi [[Telemetria e pannello]].
