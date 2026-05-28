# Parte 2: Comprendere l'Assistente AI

> 🎯 **Obiettivo**: Costruire un modello mentale chiaro di come funziona BetterCallClaude Italia, senza tecnicismi superflui.
> ⏱️ **Tempo**: 30 minuti

---

## Cosa è un MCP Server?

**MCP** = Model Context Protocol. È il sistema che collega l'AI ai database giuridici italiani in modo sicuro e strutturato.

Pensa ai MCP server come a dei "ponti" che collegano l'intelligenza artificiale alle fonti del diritto italiano. Senza di essi, l'AI non avrebbe accesso a Cassazione, normativa, giurisprudenza regionale.

### I MCP Server di BetterCallClaude Italia

| MCP Server | Contenuto | Quando Usarlo |
|---|---|---|
| **Cassazione** | Sentenze della Corte di Cassazione, Sezioni Unite, Plenum | Quando citi o cerchi giurisprudenza di legittimità |
| **Normativa Statale** | Codici, decreti, leggi, regolamenti statali | Quando devi interpretare una norma |
| **Normativa Regionale** | Leggi e regolamenti delle 20 regioni italiane | Quando il caso ha un profilo regionale (urbanistica, ambiente, sanità) |
| **Deontologia** | Codice deontologico forense, pareri CNF, casistica | Quando hai dubbi etico-professionali |

> 💡 **Nota**: I server si connettono automaticamente. Non devi configurare nulla manualmente.

---

## Architettura: Skills, Comandi, Agenti

### Come Funziona un Comando

Quando digiti un comando, ecco cosa succede "dietro le quinte":

```
Tu digiti: /cite Cass. civ., Sez. III, 10/01/2024, n. 123
         ↓
Il COMANDO (/cite) attiva la SKILL Citation
         ↓
La SKILL usa l'AGENTE specializzato (es. Agente Civile)
         ↓
L'AGENTE interroga il MCP SERVER Cassazione
         ↓
Ricevi il risultato
```

### Skills (15 skills)

Le **skills** sono il "cuore" del plugin. Ogni skill è un blocco di competenza specializzata:

- `Citation` — sa verificare citazioni
- `Research` — sa cercare norme e sentenze
- `Draft` — sa redigere atti
- `Adversarial` — sa costruire contro-argomentazioni
- ... e così via.

I **comandi** che digiti (es. `/cite`, `/research`) non fanno altro che attivare le skills corrispondenti.

### Comandi (20 comandi)

Sono i tuoi punti di accesso. Li imparerai progressivamente — non serve memorizzarli tutti subito.

### Agenti (20 agenti)

Gli **agenti** sono profili specializzati per materia. Quando fai una ricerca su diritto civile, l'Agente Civile guida il processo. Quando è un tema penale, interviene l'Agente Penale.

| Agente | Materia | Conoscenza Specifica |
|---|---|---|
| Agente Civile | Diritto civile | Contratti, responsabilità, famiglia, proprietà |
| Agente Penale | Diritto penale | Reati, procedure, esecuzione penale |
| Agente Amministrativo | Diritto amministrativo | Appalti, urbanistica, sanità, enti locali |
| Agente Tributario | Diritto tributario | Contenzioso, accertamenti, riscossione |
| Agente Lavoro | Diritto del lavoro | Licenziamenti, rapporto di lavoro, sicurezza |

### Connettori

I **connettori** sono i canali che collegano il plugin ai database esterni (Cassazione, Normattiva, banche dati regionali). Funzionano in background.

---

## Flusso dei Dati

### Domanda Fondamentale: dove vanno i miei dati?

```
┌─────────┐    ┌──────────┐    ┌──────────┐    ┌──────────────┐
│   Tu    │ → │ Comando  │ → │ Privacy  │ → │ MCP Server   │
│         │    │          │    │ Check    │    │ (remoto)     │
└─────────┘    └──────────┘    └────┬─────┘    └──────────────┘
                                    │
                              ┌─────┴─────┐
                              │ Standard  │ → Query anonimizzate
                              │ Rigorosa  │ → Solo metadati
                              │ Offline   │ → Nessuna connessione
                              └───────────┘
```

### Cosa Rimane Locale

- Il testo dei tuoi documenti
- Le tue impostazioni
- I template CLAUDE.md
- Lo storico dei comandi nel workspace

### Cosa Viene Trasmesso

- Le query di ricerca (in modalità Standard, anonimizzate)
- I metadati delle richieste (in modalità Rigorosa)
- Nulla (in modalità Offline)

---

## Privacy e Segreto Professionale

### Perché è Centrale

Nel diritto italiano, il **segreto professionale** è tutelato da:

- **Art. 622 CP** — Violazione del segreto professionale (reato penale)
- **Art. 9 D.Lgs. 96/2001** — Segreto professionale dell'avvocato
- **Art. 9 Codice Deontologico Forense** — Dovere di riservatezza

Ogni volta che inserisci dati di un cliente in un sistema esterno, devi essere certo che siano protetti.

### Livelli di Privacy

| Livello | Cosa Trasmette | Quando Usarlo | Esempio |
|---|---|---|---|
| **Standard** | Query anonimizzate, nessun dato personale | Ricerche generiche, esercizi, formazione | `/research Art. 2043 c.c.` |
| **Rigorosa** | Solo metadati, nessun testo del fascicolo | Lavoro su casi reali con dati sensibili | `/draft parere` senza inserire nomi |
| **Offline** | Nessuna connessione, solo skills locali | Casi mediatici, dati altamente confidenziali | Solo strumenti locali |

### Come Verificare la Privacy

Digita sempre:
```
/privacy
```

Vedrai:
- Il livello attivo (Standard / Rigorosa / Offline)
- Quali MCP server sono connessi
- Quali dati vengono trasmessi
- Come cambiare livello

**Esempio pratico**:
```
> /privacy

Livello attuale: Standard
Server connessi: Cassazione, Normativa Statale
Dati trasmessi: Query anonimizzate
Consiglio: Per dati sensibili, usa /privacy rigorosa
```

---

## Esercizio: Traccia un Comando

**Prova a tracciare questo comando tu stesso**:

```
/research responsabilità medica art. 2043 c.c. Cassazione 2023
```

1. Quale **comando** viene attivato? → `/research`
2. Quale **skill** entra in gioco? → `Research`
3. Quale **agente** guida la ricerca? → `Agente Civile` (responsabilità civile)
4. Quale **MCP server** viene interrogato? → `Cassazione` e `Normativa Statale`
5. Cosa viene trasmesso? → Dipende dal livello `/privacy`

---

## ✅ Checklist Comprensione

- [ ] So cos'è un MCP server e a cosa serve
- [ ] Conosco la differenza tra skill, comando e agente
- [ ] So come funziona il flusso di un comando dal mio input al risultato
- [ ] Ho verificato la modalità privacy con `/privacy`
- [ ] So quando usare Standard vs Rigorosa vs Offline
- [ ] Conosco le norme che tutelano il segreto professionale in Italia

---

> ➡️ **Prossimo passo**: [Parte 3: Costruire Confidenza](../03-building-confidence/README.md)
