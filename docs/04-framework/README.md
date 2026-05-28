# Framework Metodologico

> 🎯 **Obiettivo**: Padroneggiare il workflow unificato a 5 fasi per ogni tipo di lavoro legale.
> ⏱️ **Tempo**: 2 ore (con esercizio pratico)

---

## Il Workflow a 5 Fasi

BetterCallClaude Italia si basa su una metodologia ripetibile e scalabile, adattata dal tutorial svizzero al contesto giuridico italiano.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         WORKFLOW A 5 FASI                                   │
├──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────────────────┤
│ Briefing │→ │Esecuzione│→ │Interazione│→ │Avversariale│→ │  Sintesi Finale   │
│  (5 min) │  │ (20 min) │  │ (15 min) │  │  (15 min)  │  │    (15 min)       │
└────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘  └──────────┬──────────┘
     │             │             │             │                   │
     ▼             ▼             ▼             ▼                   ▼
Definisci      Ricerca        Affina        Stress-test        Documento
quesito       e redatti       l'output      l'argomentazione   finale pronto
```

---

## Fase 1: Briefing (5-10 min)

**Scopo**: Strutturare il quesito con chiarezza e completezza. Un briefing cattivo produce un output cattivo.

### Elementi di un Buon Briefing

1. **Oggetto**: cosa devi ottenere (parere, memoria, ricorso, contratto)
2. **Materia**: area giuridica principale
3. **Contesto fattuale**: i fatti essenziali, anonimizzati
4. **Questioni giuridiche**: i quesiti specifici
5. **Output atteso**: formato, lunghezza, tono
6. **Vincoli**: tempi, normativa applicabile, giurisprudenza di riferimento

### Comando

```
/briefing [tipo] [materia] [descrizione sintetica]
```

**Esempio**:
```
/briefing parere civile: opposizione a decreto ingiuntivo, termini, presupposti
```

### Output Atteso

Il plugin restituisce:
- Una struttura del briefing compilata
- Suggerimenti sui prossimi passi
- Indicazione degli agenti e dei MCP server coinvolti

---

## Fase 2: Esecuzione (15-30 min)

**Scopo**: Svolgere il lavoro richiesto con ricerca normativa e giurisprudenziale.

### Passaggi Tipici

1. **Ricerca normativa**
   ```
   /research Art. 643 c.p.c.
   /research Art. 633 c.p.c.
   ```

2. **Ricerca giurisprudenziale**
   ```
   /research opposizione decreto ingiuntivo Cassazione 2020-2024
   ```

3. **Redazione dell'atto o dell'analisi**
   ```
   /draft parere: opposizione a decreto ingiuntivo, 3 pagine
   ```

4. **Verifica delle citazioni inserite**
   ```
   /cite [citazione dalla bozza]
   ```

---

## Fase 3: Interazione (10-15 min)

**Scopo**: Affinare l'output attraverso dialogo con l'AI. Questa è la fase che trasforma una bozza generica in un documento professionale.

### Azioni Tipiche

- Richiedere approfondimenti su punti specifici:
  ```
  Approfondisci il punto 3 sull'eccezione di pagamento
  ```

- Chiedere riformulazioni o semplificazioni:
  ```
  Riformula la conclusione in termini più tecnici
  ```

- Verificare fonti aggiuntive:
  ```
  Aggiungi riferimenti alla giurisprudenza del Tribunale di Roma
  ```

- Adattare il tono:
  ```
  Rendi il tono più assertivo per una memoria difensiva
  ```

---

## Fase 4: Analisi Avversariale (10-15 min)

**Scopo**: Stress-test dell'argomentazione dal punto di vista contrario. Questa fase distingue un buon legale da un eccellente.

### Comando

```
/adversarial
```

### Output Atteso

L'AI costruisce contro-argomentazioni plausibili:
- Identifica debolezze logiche o giuridiche
- Costruisce tesi opposte fondate
- Valuta rischi processuali

### Come Usare l'Output

1. Leggi le contro-argomentazioni
2. Decidi quali sono fondate e quali no
3. Rafforza i punti deboli nel tuo documento
4. Prepara le repliche per l'udienza

---

## Fase 5: Sintesi Finale (10-15 min)

**Scopo**: Produrre il documento definitivo pronto per l'uso professionale.

### Checklist di Sintesi

- [ ] Revisione integrale del documento
- [ ] Verifica finale delle citazioni (`/validate`)
- [ ] Formattazione professionale
- [ ] Controllo privacy (`/privacy`)
- [ ] Rimozione di riferimenti a conversazioni AI
- [ ] Firma e presentazione

---

## Setup del Workspace per Ciascuna Fase

Organizza il tuo workspace con questa struttura:

```
workspace/
└── fascicolo-XXXX/
    ├── 01-briefing/
    │   └── briefing.md
    ├── 02-esecuzione/
    │   ├── ricerca.md
    │   └── bozza-v1.md
    ├── 03-interazione/
    │   ├── note-dialogo.md
    │   ├── bozza-v2.md
    │   └── bozza-v3.md
    ├── 04-avversariale/
    │   ├── contro-argomentazioni.md
    │   └── risk-assessment.md
    └── 05-sintesi/
        └── documento-finale.md
```

---

## Esempio Completo: Opposizione a Decreto Ingiuntivo

### Fase 1 — Briefing

```
/briefing memoria difensiva civile: opposizione a decreto ingiuntivo
Quesiti:
1. Il credito è effettivamente liquido ed esigibile?
2. La notifica è stata valida?
3. Quali eccezioni posso opporre?
```

### Fase 2 — Esecuzione

```
/research Art. 633 c.p.c. decreto ingiuntivo presupposti
/research Art. 643 c.p.c. opposizione termini
/research notifica decreto ingiuntivo difensore procura speciale Cassazione
/draft memoria opposizione decreto ingiuntivo
```

### Fase 3 — Interazione

```
Approfondisci l'analisi sull'eccezione di pagamento
Aggiungi riferimenti alla giurisprudenza più recente
Riformula il motivo 2 in termini più tecnici
```

### Fase 4 — Avversariale

```
/adversarial
```

Risposta attesa: contro-argomentazioni sul valore probatorio del bonifico, sulla validità della notifica, sull'esistenza del credito.

### Fase 5 — Sintesi

```
/validate memoria-finale.md
```

Salvataggio in `05-sintesi/memoria-opposizione-finale.md`.

---

## Gestione Documenti e Versioni

### Convenzione di Naming

```
tipo-materia-data-versione.md

Esempi:
- memoria-civile-2024-03-15-v1.md
- memoria-civile-2024-03-15-v2.md
- parere-penale-2024-03-10-v1.md
```

### Regole di Versionamento

| Cambiamento | Azione |
|---|---|
| Bozza iniziale | `v1` |
| Dopo interazione con AI | `v2` |
| Dopo analisi avversariale | `v3` |
| Versione finale | `FINALE` |

---

## ✅ Checklist Framework

- [ ] So strutturare un briefing efficace
- [ ] So eseguire ricerca normativa e giurisprudenziale
- [ ] So usare l'interazione per affinare l'output
- [ ] So usare `/adversarial` per stress-test
- [ ] So produrre un documento finale verificato
- [ ] Ho organizzato il workspace per le 5 fasi

---

> ➡️ **Prossimo passo**: [Parte 4: Fase di Briefing Avanzata](../05-briefing/README.md)
