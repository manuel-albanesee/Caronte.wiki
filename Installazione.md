# Installazione

Questa pagina riassume la procedura di installazione descritta in [README](https://github.com/manuel-albanesee/Caronte/blob/main/README.it.md) e nella [guida utente](https://github.com/manuel-albanesee/Caronte/blob/main/GUIDA.md#installazione). Per il quadro generale vedi [[Architettura]].

## Requisiti

- Git.
- Node.js 22 o successivo.
- Python 3.11 o successivo.
- Claude Code 2.1.327 o successivo.
- Python 3.13 per FastSkillRetrieval, che è obbligatorio: senza di lui l'installazione risulta incompleta.
- Su Windows, WinGet se il binario RTK manca: l'installer tenta l'installazione con WinGet.

La prima installazione scarica dipendenze da GitHub e dal Python Package Index.

## Opzione 1: CLI `caronte` (consigliata)

Registra il comando una sola volta da un clone permanente di Caronte. Su Windows, per esempio:

```powershell
git clone https://github.com/manuel-albanesee/Caronte.git C:\git\Caronte
Set-Location C:\git\Caronte
npm link
```

Poi, nella radice di ogni progetto da equipaggiare:

```powershell
caronte install-project
```

Il comando installa Caronte, ECC, Headroom, RTK e FastSkillRetrieval nella directory corrente. Con `npm link` il comando resta collegato al clone, quindi un `git pull` aggiorna anche il comando.

## Comandi della CLI

| Comando | Effetto |
| --- | --- |
| `caronte install-project` | Installa o aggiorna il kit nel progetto corrente. |
| `caronte install-project --dry-run` | Mostra le modifiche previste senza scrivere nulla. |
| `caronte install-project --verify` | Verifica file, ECC, runtime Headroom, FastSkillRetrieval e hook RTK. |
| `caronte start` | Avvia Claude Code dalla root del progetto tramite Headroom. |
| `caronte start --resume` | Passa l'opzione a Claude Code, qui per riprendere una sessione. |
| `caronte start --code-memory serena` | Abilita esplicitamente la preparazione di Serena gestita da Headroom, saltata per impostazione predefinita. |
| `caronte start --headroom-python --verbose` | Avvia Headroom con il Python dell'installazione `uv` esistente. |
| `caronte update` | Aggiorna il progetto a sessione chiusa (vedi sotto). |

## Opzione 2: far installare Claude Code

Apri Claude Code nel progetto di destinazione e incolla il prompt di installazione autonoma (file `INSTALL_PROMPT.md` del repository). L'agente ispeziona Caronte in una directory temporanea, mostra in anteprima le modifiche, installa e verifica. Poi conviene avviare una nuova sessione.

## Opzione 3: dal terminale

Clona Caronte fuori dal progetto di destinazione ed esegui lo script dal checkout. Sostituisci il percorso tra virgolette con la root del progetto:

```powershell
git clone https://github.com/manuel-albanesee/Caronte.git
cd Caronte
node install.cjs "C:\percorso\progetto" --dry-run
node install.cjs "C:\percorso\progetto"
node install.cjs "C:\percorso\progetto" --verify
```

Tieni `.claude/settings.local.json` e `.claude-routing-backups/` fuori dal controllo di versione.

## Cosa scrive l'installer

- Copia i componenti `.claude` e inserisce un blocco aggiornabile in `CLAUDE.md`.
- Integra gli hook in `.claude/settings.local.json`, conservando proxy, permessi e hook estranei.
- Scarica la release completa di ECC in `.claude/skills/ecc/` e abilita il plugin nativo.
- Scrive nei settings locali le variabili che puntano alle cartelle dei dati delle dipendenze.
- Imposta Sonnet con effort medium solo se nei settings locali non esistono già impostazioni del modello.
- Salva i backup in `.claude-routing-backups/<data>/` con un manifest dei file preesistenti.

L'installer è ripetibile: una seconda installazione identica non cambia file. Prima di scrivere verifica i conflitti sui file del kit. Se un file personalizzato collide, l'installer si ferma prima delle modifiche. I settings devono essere JSON valido.

## Dati locali in `.caronte/`

Tutti i dati locali delle dipendenze stanno in `.caronte/` nella root del progetto, esclusa da Git con un proprio `.gitignore`:

- `.caronte/.fsr`: FastSkillRetrieval, venv e indice.
- `.caronte/.headroom`: runtime, workspace e configurazione di Headroom.
- `.caronte/.rtk`: configurazione, database, recall, tee e audit di RTK. Il binario resta al gestore pacchetti.

## Variabili d'ambiente

| Variabile | Uso |
| --- | --- |
| `CARONTE_DELEGATION` | `balanced` o `strict`; sostituisce il campo `mode` di `policy.json`. Il valore `off` è ignorato. |
| `CARONTE_ECC_FULL` | Vale `1` quando il plugin ECC completo è attivo; l'installer la imposta con `--ecc-full`. |
| `CARONTE_ECC_GATEGUARD` | Percorso del GateGuard di ECC da usare prima di RTK. |
| `CARONTE_FILTER_BUILD_OUTPUT` | Con valore `0` disattiva il filtro dell'output di test e build. |
| `CARONTE_SKILL_INDEX` | Cartella alternativa dell'indice FastSkillRetrieval. |
| `CARONTE_HEADROOM_PATH` | Eseguibile Headroom salvato dall'installer. |
| `CARONTE_RTK_EXECUTABLE` | Eseguibile RTK selezionato dall'installer. |
| `FSR_HOME` | Cartella di FastSkillRetrieval. |
| `HEADROOM_WORKSPACE_DIR`, `HEADROOM_CONFIG_DIR` | Workspace e configurazione di Headroom. |
| `RTK_CONFIG_DIR`, `RTK_DB_PATH`, `RTK_RECALL_DB`, `RTK_TEE_DIR`, `RTK_AUDIT_DIR` | Dati locali di RTK. |
| `RTK_DISABLED` | Se impostata su un valore diverso da zero, falso o off, nega i comandi Bash e PowerShell. RTK è obbligatorio. |
| `CLAUDE_CODE_FORK_SUBAGENT` | Con valore `0` disattiva i fork automatici di conversazione nel progetto. |
| `CLAUDE_CODE_SUBAGENT_MODEL` | Modello dei subagent senza frontmatter; nelle impostazioni di esempio vale `sonnet`. |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | Finestra di auto-compact che può prevalere sui valori del kit. |
| `UV_TOOL_DIR` | Directory degli strumenti `uv`, usata per trovare Headroom. |

Le fonti non sono concordi su `CARONTE_SKILL_MODE`: la guida descrive il valore `off` per disattivare i suggerimenti, mentre il commento dell'hook `suggest-skills` dice che la variabile non li disattiva più. Verifica il comportamento nella tua versione prima di usarla. Anche `CARONTE_FSR_AUTOINDEX` compare nelle fonti, ma nel codice del kit non è stata trovata: non è descritta in questa pagina.

## Opzioni dell'installer

- `--dry-run`: anteprima senza scritture.
- `--verify`: verifica dell'installazione.
- `--ecc-full`: installa il plugin ECC completo.
- `--headroom-path=<eseguibile>`: usa un eseguibile Headroom già installato.
- `--ecc-path=<directory>`: usa un plugin ECC già abilitato.
- `--rtk-path=<eseguibile>`: usa un eseguibile RTK specifico.
- `--gate-rtk=<file>`: indica il modulo GateGuard di una copia ECC attendibile.
- `--headroom-python`: riusa lo stesso ambiente Python di Headroom.

## Aggiornamento

Nella root del progetto, con le sessioni chiuse:

```bash
caronte update
```

Il comando applica la revisione committata del clone locale di Caronte, poi aggiorna ECC, RTK, FastSkillRetrieval e il runtime Headroom del progetto. Per ogni componente stampa versione ed esito. Un errore lascia in uso la copia precedente e chiude con codice 1. Per avere le novità remote, esegui prima `git pull` nel clone.

## Aggiornamento automatico

Attiva una volta l'hook dal clone che usi come sorgente:

```powershell
Set-Location "C:\git\Caronte"
git pull --ff-only
node .\install.cjs --enable-auto-update
```

Poi basta `git pull --ff-only` nel clone e avviare o riprendere Claude Code nel progetto. L'hook utente `SessionStart` aggiorna i file gestiti se il clone ha una revisione più recente. Per rimuoverlo usa `node install.cjs --disable-auto-update`. Se sposti il clone, riesegui `--enable-auto-update` dalla nuova posizione. Se un'interruzione lascia `.claude-routing-backups/.caronte-install.lock`, rimuovilo solo dopo aver verificato che nessuna installazione sia in corso.

## Verifica dopo l'installazione

Esegui `caronte install-project --verify`, poi avvia Claude Code e usa `/agents` e `/hooks` per vedere cosa ha caricato la sessione. I normali permessi di Claude Code restano validi. Vedi [[Verifica e test]] per i controlli che restano da fare sul proprio ambiente.
