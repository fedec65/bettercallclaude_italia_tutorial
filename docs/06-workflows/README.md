# Parte 5: Workflow Multi-Step

> 🎯 **Obiettivo**: Progettare e salvare processi legali complessi ripetibili.
> ⏱️ **Tempo**: 1-2 ore (con creazione di un workflow personalizzato)

---

## Cos'è un Workflow?

Un **workflow** è una sequenza predefinita di comandi e operazioni che risolve un compito legale complesso. Una volta definito, può essere riutilizzato per casi simili, garantendo coerenza e risparmio di tempo.

### Vantaggi

- **Coerenza**: ogni caso della stessa tipologia segue lo stesso percorso
- **Efficienza**: non devi ricordare tutti i passaggi a memoria
- **Collaborazione**: i colleghi possono usare i tuoi workflow
- **Formazione**: i praticanti imparano la metodologia dello studio

---

## Workflow 1: Verifica Fattibilità Ricorso in Cassazione

**Scopo**: Valutare se un ricorso in Cassazione ha ragionevoli probabilità di successo.

**Tempo stimato**: 30-45 min

```
┌─────────────────────────────────────────────────────────────┐
│  WORKFLOW: FATTIBILITÀ RICORSO CASSAZIONE                   │
├─────────────────────────────────────────────────────────────┤
│  Passo 1: Estrazione motivi impugnati                       │
│  → /doc-analyze [sentenza impugnata]                        │
│                                                             │
│  Passo 2: Ricerca giurisprudenza conforme/contraria         │
│  → /research [tema] Cassazione Sez. [N] ultimi 5 anni       │
│                                                             │
│  Passo 3: Analisi avversariale                              │
│  → /adversarial sui motivi proposti                         │
│                                                             │
│  Passo 4: Redazione parere di fattibilità                   │
│  → /draft parere: fattibilità ricorso Cassazione            │
│                                                             │
│  Passo 5: Verifica finale                                   │
│  → /validate parere.md                                      │
└─────────────────────────────────────────────────────────────┘
```

**Output**: Parere di fattibilità con giudizio sintetico (favorevole / sfavorevole / condizionato).

---

## Workflow 2: Predisposizione Memoria Difensiva

**Scopo**: Costruire una memoria completa con analisi giurisprudenziale.

**Tempo stimato**: 45-60 min

```
┌─────────────────────────────────────────────────────────────┐
│  WORKFLOW: MEMORIA DIFENSIVA                                │
├─────────────────────────────────────────────────────────────┤
│  Passo 1: Briefing                                          │
│  → /briefing memoria difensiva, materia [X], fase [Y]       │
│                                                             │
│  Passo 2: Ricerca normativa e giurisprudenziale             │
│  → /research [argomenti chiave]                             │
│  → /research [argomenti chiave] Cassazione                  │
│                                                             │
│  Passo 3: Analisi avversariale                              │
│  → /adversarial                                             │
│                                                             │
│  Passo 4: Redazione bozza                                   │
│  → /draft memoria difensiva                                 │
│                                                             │
│  Passo 5: Interazione e affinamento                         │
│  → Approfondisci [punto]                                    │
│  → Riformula [sezione]                                      │
│                                                             │
│  Passo 6: Validazione citazioni                             │
│  → /validate memoria-finale.md                              │
└─────────────────────────────────────────────────────────────┘
```

**Output**: Memoria difensiva pronta per la firma e la presentazione.

---

## Workflow 3: Redazione Contratto con Conformità

**Scopo**: Redigere un contratto verificando conformità normativa statale e regionale.

**Tempo stimato**: 60-90 min

```
┌─────────────────────────────────────────────────────────────┐
│  WORKFLOW: CONTRATTO CON CONFORMITÀ                         │
├─────────────────────────────────────────────────────────────┤
│  Passo 1: Briefing tipo contratto                           │
│  → /briefing contratto [tipologia], parti [anonimizzate]    │
│                                                             │
│  Passo 2: Redazione bozza                                   │
│  → /draft contratto                                         │
│                                                             │
│  Passo 3: Analisi conformità normativa statale              │
│  → /statale [settore, es. locazione commerciale]            │
│                                                             │
│  Passo 4: Analisi conformità regionale (se necessario)      │
│  → /regionale [Regione] [settore]                           │
│                                                             │
│  Passo 5: Revisione clausole critiche                       │
│  → /doc-analyze per clausole penali, risoluzione, ecc.      │
│                                                             │
│  Passo 6: Sintesi finale                                    │
│  → Revisione integrale e validazione                        │
└─────────────────────────────────────────────────────────────┘
```

**Output**: Contratto con nota di conformità allegata.

---

## Workflow 4: Analisi Conformità Regionale

**Scopo**: Verificare l'applicabilità di una normativa regionale specifica.

**Tempo stimato**: 20-30 min

```
┌─────────────────────────────────────────────────────────────┐
│  WORKFLOW: CONFORMITÀ REGIONALE                             │
├─────────────────────────────────────────────────────────────┤
│  Passo 1: Identificazione regione e settore                 │
│  → /regionale [Regione] [settore]                           │
│                                                             │
│  Passo 2: Ricerca normativa regionale specifica             │
│  → /research [argomento] [Regione] legge regionale          │
│                                                             │
│  Passo 3: Verifica conformità documento                     │
│  → /doc-analyze [documento da verificare]                   │
│                                                             │
│  Passo 4: Sintesi                                           │
│  → Elenco norme applicabili + eventuali discrepanze         │
└─────────────────────────────────────────────────────────────┘
```

**Output**: Nota di conformità regionale con norme applicabili e gap evidenziati.

---

## Salvataggio e Riutilizzo dei Workflow

### Formato Standard

Salva ogni workflow in un file `.md` con questa struttura:

```markdown
# Workflow: [Nome]

**Scopo**: [Descrizione]
**Tempo stimato**: [N] min
**Materia**: [Area giuridica]

## Prerequisiti
- [ ] Prerequisito 1
- [ ] Prerequisito 2

## Passaggi

### Passo 1: [Titolo]
**Comando**: `[comando]`
**Output atteso**: [Descrizione]
**Tempo**: [N] min

### Passo 2: [Titolo]
...

## Checklist di Completamento
- [ ] Passo 1 completato
- [ ] Passo 2 completato
...

## Note
[Eventuali avvertenze, varianti, collegamenti ad altri workflow]
```

### Dove Salvarli

```
templates/workflows/
├── fattibilita-cassazione.md
├── memoria-difensiva.md
├── contratto-conformita.md
├── conformita-regionale.md
└── [il-tuo-workflow.md]
```

### Condivisione nello Studio

1. Salva i workflow nella cartella condivisa del workspace
2. Nomina un responsabile per la manutenzione
3. Aggiorna quando cambia la normativa o il plugin
4. Forma i nuovi arrivati sui workflow standard dello studio

---

## Esercizio: Crea il Tuo Primo Workflow

**Istruzioni**:
1. Scegli un compito che ripeti spesso (es. "verifica di un contratto di locazione", "preparazione di una memoria in materia tributaria")
2. Definisci gli input e gli output
3. Scomponi in passaggi con comandi specifici
4. Stima il tempo per ogni passaggio
5. Scrivi il file in `templates/workflows/`

---

## ✅ Checklist Workflow

- [ ] So cos'è un workflow e perché è utile
- [ ] Conosco i 4 workflow standard proposti
- [ ] So salvare un workflow nel formato standard
- [ ] So condividere i workflow con il mio studio
- [ ] Ho creato almeno un workflow personalizzato

---

> ➡️ **Prossimo passo**: [Parte 6: Libreria di Scenari](../07-scenarios/README.md)
