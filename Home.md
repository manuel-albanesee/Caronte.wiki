# Caronte

**Delega a Claude Code con fiducia. Accetta solo ciò che il diff Git dimostra.**

Caronte è un kit di orchestrazione e verifica per Claude Code. Si installa in un singolo progetto e trasforma «l'agente dice di aver finito» in qualcosa di verificabile.

## Cosa fa

- **Validazione dei brief:** ogni delega porta OBIETTIVO, INPUT, FATTI, VINCOLI, USCITA e VERIFICA; un hook rifiuta i brief incompleti.
- **Routing dei modelli:** ricerca a Haiku, implementazione circoscritta a Haiku o Sonnet, decisioni ad alto impatto a Opus, con un tetto per classe (`.claude/routing/policy.json`).
- **Consegna per diff:** baseline e piano dei test prima, ricevuta dei test dopo; il report del worker non basta ad accettare il lavoro.
- **Fasi ICM:** lavoro a più fasi, riprendibile tra sessioni, con gate prima e check dopo ogni fase. Vedi [[Task e fasi ICM]].
- **Recupero delle skill** con FastSkillRetrieval, **pannello dei subagent** e **telemetria locale**.

## Pagine

- [[Task e fasi ICM]]: hook TaskCreated e TaskCompleted e barra dei task.

## Documentazione nel repository

- [README](https://github.com/manuel-albanesee/Caronte/blob/main/README.it.md)
- [Guida all'installazione e all'uso](https://github.com/manuel-albanesee/Caronte/blob/main/GUIDA.md)
- [Fasi ICM e ripristino](https://github.com/manuel-albanesee/Caronte/blob/main/.claude/routing/ICM.md)
- [Verifica](https://github.com/manuel-albanesee/Caronte/blob/main/VERIFICA.md)
