# Parte 3: Costruire Confidenza

> 🎯 **Obiettivo**: Esercizi pratici progressivi per costruire sicurezza nell'uso quotidiano.
> ⏱️ **Tempo**: 1 ora

---

## Come Usare Questa Sezione

- Esegui ogni esercizio in ordine — sono strutturati per difficoltà crescente
- Usa la cartella di progetto creata nel Quick Start
- Compila la checklist di autovalutazione dopo ogni esercizio
- Se un esercizio non funziona, controlla il [Troubleshooting](../09-reference/troubleshooting.md)

---

## Esercizio 1 — Verifica di una Citazione (5 min)

**Scenario**: Hai ricevuto una memoria avversaria che cita una sentenza della Cassazione. Prima di usarla nel tuo contro-ricorso, vuoi verificarne l'esattezza.

**Dati dell'esercizio** (usa questa citazione):
```
Cass. civ., Sez. III, sent. 4 agosto 2020, n. 17756
```

**Comando da eseguire**:
```
/cite Cass. civ., Sez. III, sent. 4 agosto 2020, n. 17756
```

**Cosa verificare nell'output**:
- [ ] La sentenza esiste nel database
- [ ] La Sezione è effettivamente la III (civile)
- [ ] La data corrisponde
- [ ] Il numero è esatto
- [ ] Il principio di diritto è coerente con la materia citata

**Domanda di riflessione**: Se la citazione fosse errata (es. Sezione sbagliata o numero inesistente), cosa faresti prima di presentare il tuo atto?

---

## Esercizio 2 — Ricerca su Quesito Semplice (10 min)

**Scenario**: Devi verificare il regime di responsabilità civile per danno da circolazione stradale.

### Passo 1: Ricerca dell'articolo base

**Comando**:
```
/research Art. 2054 c.c.
```

**Cosa verificare**:
- [ ] L'articolo è correttamente estratto
- [ ] Le modifiche successive sono indicate
- [ ] La giurisprudenza collegata è rilevante

### Passo 2: Ricerca giurisprudenziale specifica

**Comando**:
```
/research responsabilità civile circolazione stradale Cassazione 2023 2024
```

**Cosa verificare**:
- [ ] Le sentenze sono della Cassazione civile
- [ ] Le date rientrano nell'arco 2023-2024
- [ ] I principi sono applicabili al caso concreto

### Passo 3: Verifica di una sentenza trovata

Scegli una sentenza dall'output del Passo 2 e verificala con `/cite`.

---

## Esercizio 3 — Analisi di una Sentenza (15 min)

**Scenario**: Hai estratto una sentenza da un database italiano e vuoi un'analisi strutturata per estrarne il principio di diritto e i fatti rilevanti.

### Preparazione

1. Cerca online (es. su un database giuridico) una sentenza della Cassazione recente su un tema a tua scelta
2. Copia il testo in un file `sentenza-esercizio.md` nel tuo workspace
3. **Anonimizza** i nomi delle parti (sostituisci con "X" e "Y")

### Esecuzione

**Comando**:
```
/doc-analyze sentenza-esercizio.md
```

**Cosa verificare nell'output**:
- [ ] Le parti sono correttamente identificate
- [ ] I motivi sono sintetizzati con precisione
- [ ] Il principio di diritto è evidenziato chiaramente
- [ ] La decisione è riassunta correttamente

**Confronto**: L'analisi dell'AI corrisponde alla tua lettura della sentenza? Quali differenze noti?

---

## Esercizio 4 — Redazione di un Memo (20 min)

**Scenario**: Devi preparare un memo interno per il tuo studio su un quesito giuridico.

### Briefing

**Comando**:
```
/briefing memo interno: responsabilità medica, regime della prova, giurisprudenza Cassazione recente
```

### Ricerca Preliminare

**Comando**:
```
/research responsabilità medica prova libera art. 2043 c.c. Cassazione 2022-2024
```

### Redazione

**Comando**:
```
/draft memo: responsabilità medica e prova libera, 2 pagine, tono professionale per studio legale
```

**Cosa verificare nel memo generato**:
- [ ] La struttura è professionale (introduzione, analisi, conclusioni)
- [ ] Le fonti (norme e giurisprudenza) sono citate
- [ ] Il linguaggio è appropriato per un memo interno
- [ ] Le conclusioni sono operative

**Azione**: Salva il memo nella cartella del workspace come `memo-responsabilita-medica.md`.

---

## Esercizio 5 — Verifica Citazioni Multiple (30 min)

**Scenario**: Hai un atto di 10 pagine con molte citazioni. Vuoi verificarle tutte prima della firma e della presentazione.

### Preparazione

1. Apri il file [atto-esercizio.md](atto-esercizio.md) fornito con questo tutorial
2. Leggilo e verifica tu stesso visivamente le citazioni
3. **Anonimizza** eventuali dati reali se lo usi come modello

### Esecuzione

**Comando**:
```
/validate atto-esercizio.md
```

**Cosa verificare nel report**:
- [ ] Tutte le citazioni sono state analizzate
- [ ] Eventuali errori sono chiaramente segnalati
- [ ] I formati sono uniformi
- [ ] Le sentenze inesistenti sono evidenziate

### Confronto

Confronta il tuo controllo visivo con il report di `/validate`. Hai trovato gli stessi problemi? Ce n'erano di cui non ti eri accorto?

---

## Esercizio Bonus — Pipeline Completa (15 min)

**Scenario**: Vuoi vedere come funziona il workflow a 5 fasi su un quesito completo.

**Comando**:
```
/legal-5step Parere su opposizione a decreto ingiuntivo: termini, presupposti, probabilità di successo
```

**Osserva**:
1. Come il plugin struttura il briefing automaticamente
2. Quali ricerche esegue
3. Come affina l'output
4. Quali contro-argomentazioni genera
5. Come sintetizza il documento finale

---

## Checklist di Autovalutazione Finale

### Competenze Tecniche
- [ ] Esercizio 1 completato: so usare `/cite` per verificare una citazione
- [ ] Esercizio 2 completato: so usare `/research` per ricerche normative e giurisprudenziali
- [ ] Esercizio 3 completato: so usare `/doc-analyze` per analizzare una sentenza
- [ ] Esercizio 4 completato: so usare `/briefing` e `/draft` per redigere un memo
- [ ] Esercizio 5 completato: so usare `/validate` per controlli bulk

### Competenze di Verifica
- [ ] So riconoscere quando un'output dell'AI va verificato
- [ ] So confrontare l'analisi dell'AI con la mia lettura personale
- [ ] So individuare citazioni sospette o "allucinate"

### Competenze di Privacy
- [ ] Ho verificato `/privacy` prima di ogni esercizio
- [ ] So quando usare dati reali vs dati anonimizzati
- [ ] Ho salvato i documenti solo nella cartella locale del workspace

---

## Prossimi Passi Consigliati

Se hai completato tutti gli esercizi con successo, sei pronto per la metodologia avanzata:

> ➡️ [Framework Metodologico](../04-framework/README.md) — Il workflow a 5 fasi per ogni tipo di lavoro legale

Se qualche esercizio ti ha dato difficoltà, ripassalo prima di proseguire. La confidenza con i comandi base è fondamentale per usare efficacemente le funzionalità avanzate.
