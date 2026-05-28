# Parte 7: Collaborazione e Workflow di Studio

> 🎯 **Obiettivo**: Lavorare in team su uno stesso fascicolo in modo efficiente e sicuro.
> ⏱️ **Tempo**: 1 ora (setup iniziale)

---

## Multi-Avvocato su uno Stesso Fascicolo

### Ruoli e Permessi

In uno studio strutturato, è utile definire chi fa cosa quando si usa BetterCallClaude Italia.

| Ruolo | Permessi nel Workspace | Tipico Utilizzo |
|---|---|---|
| **Partner / Titolare** | Lettura, scrittura, configurazione workflow, privacy, approvazione finale | Supervisione, responsabilità professionale finale, verifica output |
| **Associato Senior** | Lettura, scrittura, esecuzione comandi, creazione workflow | Esecuzione del lavoro legale complesso, analisi avversariale |
| **Associato Junior** | Lettura, scrittura, esecuzione comandi base | Ricerche, bozze, prime stesure |
| **Praticante** | Lettura, esecuzione comandi limitati (`/research`, `/cite`) | Ricerche giurisprudenziali, verifica citazioni sotto supervisione |
| **Segreteria / PM** | Lettura documenti finali, gestione file, organizzazione scadenze | Archiviazione, monitoraggio tempi, coordinamento |

### Esempio di Assegnazione

```
Fascicolo: Risarcimento Danno X vs Y
├── Briefing        → Partner
├── Ricerca         → Praticante + revisione Associato
├── Bozza           → Associato Junior
├── Interazione     → Associato Senior
├── Avversariale    → Associato Senior
├── Sintesi Finale  → Partner (firma)
└── Presentazione   → Segreteria
```

---

## Condivisione di Workspace

### Struttura Consigliata per Studio

```
workspace-studio/
├── condiviso/
│   ├── templates/           → Template CLAUDE.md dello studio
│   ├── workflows/           → Workflow standardizzati
│   └── policy/              → Policy uso AI nello studio
├── fascicoli/
│   ├── 2024-civ-001/       → Cartella per fascicolo
│   ├── 2024-pen-015/
│   └── ...
└── archivio/
    └── [fascicoli chiusi]
```

### Template Condivisi

Salva i template nella cartella `condiviso/templates/`:

```
condiviso/templates/
├── civile-studio.md
├── penale-studio.md
├── amministrativo-studio.md
├── tributario-studio.md
├── lavoro-studio.md
└── README.md  → Indice e istruzioni d'uso
```

### Workflow Condivisi

Documenta i workflow dello studio in `condiviso/workflows/`:

```
condiviso/workflows/
├── README.md
├── memoria-difensiva-standard.md
├── parere-urgente.md
├── verifica-citazioni-bulk.md
└── ...
```

---

## Audit Trail e Responsabilità

### Tracciabilità

Ogni comando eseguito è loggato nel workspace. Per garantire tracciabilità:

1. **Usa nomi file esplicativi** con iniziali e data:
   ```
   memo-FC-2024-03-15-v1.md
   memoria-difesa-MS-2024-03-20-v2.md
   parere-finale-GV-2024-04-01.md
   ```

2. **Mantieni uno storico** delle versioni:
   ```
   02-esecuzione/
   ├── bozza-v1-FC.md
   ├── bozza-v2-MS.md
   └── bozza-v3-GV-FINALE.md
   ```

3. **Documenta le decisioni** in un file `decisioni.md`:
   ```markdown
   ## Decisioni Fascicolo 2024-civ-001

   - 15/03/2024: Scelta di opporsi a decreto ingiuntivo (Partner)
   - 18/03/2024: Strategia difensiva approvata (Partner)
   - 20/03/2024: Memoria redatta con supporto AI (Associato Senior)
   ```

### Responsabilità Professionale

| Aspetto | Chi è Responsabile | Come Documentare |
|---|---|---|
| Prodotto finale | Partner / Titolare | Firma e presentazione |
| Verifica fonti | Associato Senior | Checklist verifica |
| Uso dell'AI | Tutti gli operatori | Policy dello studio |
| Privacy e segreto | Tutti gli operatori | Log `/privacy` |

**Principio fondamentale**: L'AI è uno strumento. La verifica finale, la firma e la responsabilità professionale sono sempre dell'avvocato.

---

## Flusso di Lavoro Consigliato per lo Studio

```
┌─────────────────────────────────────────────────────────────┐
│              FLUSSO DI LAVORO STUDIO                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Praticante                                                 │
│  └── Ricerca preliminare normativa e giurisprudenziale      │
│      → /research, /cite                                     │
│                                                             │
│  Associato Junior                                           │
│  └── Bozza iniziale, compilazione template                  │
│      → /briefing, /draft                                    │
│                                                             │
│  Associato Senior                                           │
│  └── Revisione, analisi avversariale, affinamento           │
│      → /adversarial, interazione                            │
│                                                             │
│  Partner                                                    │
│  └── Verifica finale, approvazione, firma                   │
│      → /validate, /privacy                                  │
│                                                             │
│  Segreteria                                                 │
│  └── Presentazione, archiviazione, monitoraggio scadenze    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Policy dello Studio sull'Uso dell'AI

È consigliabile redigere una policy interna. Elementi essenziali:

1. **Chi può usare l'AI**: tutti, solo gli associati, solo con supervisione?
2. **Per quali compiti**: ricerche, bozze, verifiche, tutto?
3. **Livello di privacy minimo**: Standard o Rigorosa?
4. **Verifica obbligatoria**: chi deve validare le citazioni?
5. **Documentazione**: si documenta l'uso dell'AI nel fascicolo?

### Esempio di Policy Minima

```markdown
# Policy Uso BetterCallClaude Italia

1. **Livello privacy**: Rigorosa per tutti i fascicoli con dati reali
2. **Verifica citazioni**: Obbligatoria per tutti gli atti da presentare
3. **Supervisione**: Il Partner approva tutti gli output AI prima della firma
4. **Formazione**: Praticanti autorizzati solo a /research e /cite
5. **Documentazione**: Indicare l'uso dell'AI in una nota interna al fascicolo
```

---

## Checklist Collaborazione

- [ ] Workspace condiviso configurato con permessi corretti
- [ ] Template dello studio caricati in `condiviso/templates/`
- [ ] Workflow standard documentati in `condiviso/workflows/`
- [ ] Modalità privacy verificata per tutti i collaboratori (`/privacy`)
- [ ] Sistema di versionamento dei documenti attivo
- [ ] Policy interna sull'uso dell'AI redatta e comunicata
- [ ] Audit trail funzionante (nomi file con iniziali e data)

---

> ➡️ **Prossimo passo**: [Riferimenti e Risorse](../09-reference/)
