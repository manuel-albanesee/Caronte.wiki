# Caronte: wiki

**Delega a Claude Code con fiducia. Accetta solo ciò che il diff Git dimostra.**

Caronte è un kit di orchestrazione e verifica per Claude Code. Si installa in un singolo progetto e trasforma l'affermazione «l'agente dice di aver finito» in qualcosa che si può controllare: un brief validato, una baseline Git, una ricevuta dei test e il diff reale letto dall'orchestratore.

Questa wiki raccoglie in italiano il contenuto delle fonti del repository (README, guida utente, documenti tecnici, telemetria, dipendenze, verifica e regole di routing). Dove una fonte non descrive un dettaglio, la pagina lo omette invece di inventarlo.

## Da dove iniziare

- Se vuoi installare Caronte in un progetto, leggi [[Installazione]].
- Se vuoi capire come sono collegati coordinatore, specialisti e hook, leggi [[Architettura]].
- Se vuoi capire perché un brief viene rifiutato, leggi [[Validazione dei brief]].

## Pagine della wiki

- [[Installazione]]: requisiti, comandi della CLI `caronte`, aggiornamento, variabili d'ambiente.
- [[Architettura]]: coordinatore, specialisti, flusso della delega e componenti del kit.
- [[Validazione dei brief]]: le sei sezioni obbligatorie, i metadati e le regole dell'hook.
- [[Routing dei modelli]]: classi di lavoro, tetti di modello ed effort, ESCALATION, modalità balanced e strict.
- [[Consegna per diff]]: piano, baseline, ricevuta dei test, revisione e handoff.
- [[Fasi ICM]]: manifest, gate, check, status e ripresa di un lavoro a più fasi.
- [[Task e fasi ICM]]: collegamento tra la barra dei task di Claude Code e le fasi ICM.
- [[Hook di riferimento]]: tabella di ogni hook del kit, con evento, effetto e condizioni di blocco.
- [[Telemetria e pannello]]: raccolta locale, filtro dell'output di test e build, pannello dei subagent.
- [[Dipendenze]]: ECC, Headroom, RTK, FastSkillRetrieval e come si aggiornano.
- [[Verifica e test]]: cosa è stato provato, con quali limiti, e i comandi di collaudo.
- [[Contribuire]]: politica sui contributi, licenza e crediti.

## Principi

- Il report di un worker serve a orientarsi. L'accettazione si basa sul diff Git e sulle ricevute.
- I test eseguiti da un worker sono solo quelli mirati del piano. La suite completa spetta all'orchestratore, dopo la revisione.
- Le fasi ICM registrano dipendenze e output, così una ripresa riparte dal primo punto che richiede ancora lavoro.
- Caronte non dichiara risparmi di token misurati: i dati sui token compaiono solo quando sono stati misurati, con il loro perimetro.

## Fonti nel repository

- [README italiano](https://github.com/manuel-albanesee/Caronte/blob/main/README.it.md)
- [Guida utente](https://github.com/manuel-albanesee/Caronte/blob/main/GUIDA.md)
- [Telemetria](https://github.com/manuel-albanesee/Caronte/blob/main/TELEMETRY.md)
- [Dipendenze](https://github.com/manuel-albanesee/Caronte/blob/main/DIPENDENZE.md)
- [Verifica](https://github.com/manuel-albanesee/Caronte/blob/main/VERIFICA.md)
- [Fasi ICM e ripristino](https://github.com/manuel-albanesee/Caronte/blob/main/.claude/routing/ICM.md)
- [Consegna e revisione](https://github.com/manuel-albanesee/Caronte/blob/main/.claude/routing/CONSEGNA.md)
- [Contribuire](https://github.com/manuel-albanesee/Caronte/blob/main/CONTRIBUTING.md)

## Stato della wiki

La wiki descrive la versione 2.4.0 del kit, come indicato nella guida utente. Quando una fonte cambia, la pagina corrispondente va aggiornata nello stesso passaggio. Le sezioni marcate come non verificate nelle fonti restano tali anche qui.
