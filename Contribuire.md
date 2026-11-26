# Contribuire

Questa pagina riassume [CONTRIBUTING.md](https://github.com/manuel-albanesee/Caronte/blob/main/CONTRIBUTING.md) e la parte della licenza del [README](https://github.com/manuel-albanesee/Caronte/blob/main/README.it.md) che riguarda chi usa o modifica il progetto.

## Cosa è benvenuto

Segnalazioni di bug, riscontri sull'uso e proposte sono benvenuti. Per una segnalazione usa esempi sintetici. Non includere log, dati di telemetria, credenziali, segreti o codice proprietario. Il materiale di telemetria e i log possono contenere percorsi o dati del tuo progetto: prima di condividerli, rimuovi tutto ciò che è sensibile.

## Patch di codice

Prima di inviare una patch di codice, contatta il maintainer. Il maintainer, Manuel Albanese, mantiene il materiale originale di Caronte e concede le licenze di runtime commerciali.

Una patch che contiene materiale originale di terze parti può essere accettata solo dopo un accordo tra maintainer e contributore, che trasferisca al maintainer il copyright necessario nei limiti consentiti dalla legge applicabile. Aprire una pull request da sola non trasferisce la titolarità.

## Materiali MIT inclusi

I materiali MIT inclusi nel kit mantengono la propria licenza, descritta in [NOTICE.md](https://github.com/manuel-albanesee/Caronte/blob/main/NOTICE.md). Non vanno considerati parte del materiale originale di Caronte.

## Licenza di Caronte

Il materiale originale di Caronte è di proprietà di Manuel Albanese e usa la Caronte Source-Available License v2.0 (file `LICENSE` del repository). Secondo il README:

- lo sviluppo, il test e la CI/CD dei prodotti che vendi sono gratuiti;
- eseguire Caronte come parte di un prodotto o servizio a pagamento richiede una licenza commerciale di runtime separata.

## Crediti da includere

Se usi Caronte per sviluppare un progetto, includi nel README, nei credits o nella documentazione equivalente di quel progetto questo riconoscimento:

> Developed with Caronte by Manuel Albanese (@manuel-albanesee).

I progetti privati possono mantenere il riconoscimento privato.

## Crediti del progetto

- Jake Van Clief, creatore di ICM Architect, e Jake Van Clief e David McDermott, autori dell'articolo su ICM.
- Affaan Mustafa e i contributori di ECC per i profili degli specialisti.
- I contributori di RTK per il filtraggio dell'output shell.
- Manuel Albanese, autore di FastSkillRetrieval, licenza MIT, per l'indice di ricerca di skill, agent e comandi.

## Come fare una segnalazione utile

Una buona segnalazione descrive:

- la versione di Caronte e di Claude Code, con il sistema operativo;
- il comando o la procedura che hai seguito, con un esempio sintetico;
- il comportamento atteso e quello osservato;
- l'esito di `--verify` o dei test pertinenti, se li hai eseguiti.

Non includere estratti di transcript, prompt reali, percorsi privati o contenuti del progetto. Per il contesto di verifica vedi [[Verifica e test]].

## Dove leggere prima di proporre una modifica

- [[Architettura]]: come sono collegati coordinatore, specialisti e hook.
- [[Hook di riferimento]]: quali hook esistono e quando bloccano.
- [[Routing dei modelli]]: classi e tetti, da cambiare solo con evidenze.

Una modifica ai contratti del kit va verificata con i test pertinenti, e l'impatto sulle installazioni esistenti va descritto nella segnalazione.
