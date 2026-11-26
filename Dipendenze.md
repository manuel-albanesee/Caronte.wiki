# Dipendenze

Questa pagina riassume [DIPENDENZE.md](https://github.com/manuel-albanesee/Caronte/blob/main/DIPENDENZE.md). Ogni componente esterno ha una propria modalità di aggiornamento. Il kit controlla gli aggiornamenti all'avvio di una sessione e l'utente può forzare l'aggiornamento con `caronte update`.

## Controllo all'avvio

Dopo l'installazione avvia Claude Code come al solito, anche tramite Headroom. L'hook `SessionStart` esegue il controllo sulle nuove sessioni e alla ripresa. Recupera le release stabili dai repository ufficiali di ECC e RTK e applica gli aggiornamenti. Per FastSkillRetrieval e Headroom segnala soltanto la nuova versione, perché la loro installazione è lunga o l'eseguibile può essere in uso.

Lo stato dell'ultima verifica è in `claude-routing-deps/status.json` nei metadati Git del worktree. Una sessione riuscita può mostrare all'utente il cambio di versione.

## Componenti

| Componente | Come si aggiorna |
| --- | --- |
| ECC | Il kit include sette profili adattati da ECC 2.2.3 (`ecc-build-error-resolver`, `ecc-code-reviewer`, `ecc-csharp-reviewer`, `ecc-java-build-resolver`, `ecc-java-reviewer`, `ecc-tdd-guide`, `ecc-typescript-reviewer`), con i sorgenti di riferimento e la licenza MIT. All'avvio recupera le nuove revisioni compatibili degli stessi riferimenti, verifica commit, hash dei blob e formato, poi attiva il gruppo completo. Le regole, i modelli e i tool del kit restano definiti nei profili locali. |
| RTK | L'installer lo rileva e lo installa se manca. Il binario resta al gestore pacchetti. Configurazione, database, recall, tee e audit stanno in `.caronte/.rtk`. RTK è obbligatorio su Bash e PowerShell. All'avvio, se c'è una release compatibile più recente, tenta l'aggiornamento tramite WinGet, Homebrew o Cargo, dove l'installazione è riconosciuta. Una copia installata a mano resta utilizzabile. |
| Claude Code | L'installazione nativa ha un proprio canale di aggiornamento. Le installazioni tramite gestore pacchetti seguono il gestore. |
| Node, Git e Python | Node 22 o successivo esegue il kit. Git scarica i repository delle dipendenze. Python 3.11 o successivo crea l'ambiente di Headroom. |
| ICM | Template e metodologia sono inclusi nel kit, con licenza e riferimenti propri. Il loro aggiornamento segue le versioni del kit, perché deve restare compatibile con manifest e ricevute già creati. |
| Headroom | L'installer riusa una CLI funzionante nel PATH. Se manca, scarica la release 0.44.0 e installa la CLI con il proxy in `.caronte/.headroom/.venv/`. Workspace e configurazione stanno in `.caronte/.headroom/workspace` e `.caronte/.headroom/config`. `caronte update` porta il runtime del progetto all'ultima release stabile della stessa major, verificando versione e avvio. Una CLI esterna resta al suo gestore. |
| FastSkillRetrieval | L'installer lo scarica dal repository ufficiale a una revisione fissata e lo installa in `.caronte/.fsr/venv`. Il progetto non pubblica release: `caronte update` segue il ramo predefinito, solo in avanti rispetto alla revisione installata e senza cambio di major. Richiede Python 3.13. |
| Caveman | Configurazione e aggiornamento indipendenti. |

## FastSkillRetrieval

L'indice si costruisce o si aggiorna in background a ogni avvio di sessione con `init-index --if-stale`, che lo ricostruisce solo se skill, agent o comandi sono cambiati. La prima costruzione richiede circa 3 minuti. L'indicizzazione non si disattiva. Finché l'indice non è pronto le deleghe vengono respinte, con il motivo `fsr_index`.

`caronte update` verifica il `pyproject.toml` con l'hash Git e l'import del pacchetto, poi registra la revisione nel campo `caronte-fsr-revision`. Il percorso del progetto è `.caronte/.fsr`, e la variabile `FSR_HOME` punta a quella cartella.

## ECC

Il kit include i profili adattati da ECC. Il plugin ECC completo, che include catalogo, agenti nativi e hook, viene configurato dall'installer. La provenienza dei riferimenti inclusi è in `.claude/routing/ecc/manifest.json`. I riferimenti aggiornati si salvano nella cache Git e vengono indicati ai profili solo quando partono. Per tornare ai riferimenti inclusi si rimuove il puntatore `ecc-current.json` dalla cache Git. Il successivo avvio tenterà di nuovo l'aggiornamento, se disponibile.

Vedi [[Installazione]] per il plugin ECC completo e [[Architettura]] per il suo ruolo.

## Limiti dell'aggiornamento

Il controllo usa HTTPS verso GitHub. Senza rete, con API limitata, su un cambio di major, oppure se una release ECC rimuove o cambia in modo incompatibile un profilo, resta in uso la copia valida precedente. Il risultato è registrato nello stato locale. Gli aggiornamenti di RTK dipendono anche dalla disponibilità del pacchetto presso il gestore. Per consultare le release pubbliche non serve alcuna credenziale GitHub.

## Aggiornamento manuale

Nella root del progetto, con le sessioni chiuse:

```bash
caronte update
```

Il comando applica il kit dal clone locale, poi aggiorna ECC, RTK, FastSkillRetrieval e Headroom. Per ogni componente stampa versione ed esito. Un errore lascia in uso la copia precedente e termina con codice 1. Un errore su RTK o WinGet non impedisce l'aggiornamento del kit.

## Collegamenti alle release

- [Rilasci ECC](https://github.com/affaan-m/ECC/releases)
- [Rilasci RTK](https://github.com/rtk-ai/rtk/releases)
- [Rilasci Headroom](https://github.com/headroomlabs-ai/headroom/releases)
- [FastSkillRetrieval](https://github.com/manuel-albanesee/FastSkillRetrieval)
- [Aggiornamenti di Claude Code](https://code.claude.com/docs/en/setup#auto-updates)

Per i dettagli sulla verifica di questi componenti vedi [[Verifica e test]].
