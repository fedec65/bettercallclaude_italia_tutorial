# Parte 6: Libreria di Scenari Reali

> 🎯 **Obiettivo**: Esempi pratici completi che puoi adattare immediatamente al tuo studio.
> ⏱️ **Tempo**: 2+ ore (se eseguiti tutti)

---

## Come Usare gli Scenari

Ogni scenario segue una struttura uniforme:

```
Contesto → Obiettivo → Comandi → Output atteso → Note di verifica
```

**Consigli**:
- Inizia dagli scenari 1-3 per consolidare le basi
- Procedi con 4-6 per l'uso avanzato
- Gli scenari 7-8 sono per situazioni specifiche
- Adatta i comandi al tuo caso concreto, sostituendo i dati di esempio

---

## Indice degli Scenari

| N° | Scenario | Difficoltà | Tempo |
|---|---|---|---|
| 1 | [Ricerca Giurisprudenziale](#scenario-1-ricerca-giurisprudenziale) | ⭐ Facile | 10 min |
| 2 | [Redazione di un Parere Legale](#scenario-2-redazione-di-un-parere-legale) | ⭐ Facile | 15 min |
| 3 | [Verifica di una Sentenza di Merito](#scenario-3-verifica-di-una-sentenza-di-merito) | ⭐⭐ Medio | 20 min |
| 4 | [Analisi Conformità Regionale](#scenario-4-analisi-conformità-regionale) | ⭐⭐ Medio | 20 min |
| 5 | [Strategia Processuale](#scenario-5-strategia-processuale) | ⭐⭐⭐ Avanzato | 30 min |
| 6 | [Traduzione di Documento Legale](#scenario-6-traduzione-di-documento-legale) | ⭐⭐ Medio | 15 min |
| 7 | [Controllo Citazioni in un Atto](#scenario-7-controllo-citazioni-in-un-atto) | ⭐⭐ Medio | 20 min |
| 8 | [Analisi Avversariale per Udienza](#scenario-8-analisi-avversariale-per-udienza) | ⭐⭐⭐ Avanzato | 25 min |

---

## Scenario 1: Ricerca Giurisprudenziale

**Difficoltà**: ⭐ Facile  
**Tempo**: 10 min

### Contesto
Devi preparare una memoria sui requisiti del danno ingiusto nella responsabilità medica. Ti serve la giurisprudenza della Cassazione più recente.

### Obiettivo
Trovare sentenze della Cassazione degli ultimi 5 anni su responsabilità medica e regime della prova.

### Comandi

```
/research responsabilità medica danno ingiusto prova libera Cassazione 2020-2024
```

Scegli una sentenza dall'output e verificala:
```
/cite Cass. civ., Sez. III, [data], [numero]
```

Approfondisci un aspetto specifico:
```
/research responsabilità medica consenso informato Cassazione 2022-2024
```

### Output Atteso
Elenco di sentenze rilevanti con:
- Data e numero
- Sezione della Cassazione
- Estratto del principio di diritto
- Indicazione di rilevanza per il caso

### Note di Verifica
- [ ] Le sentenze sono della Sezione competente (III per civile)
- [ ] Le date rientrano nell'arco temporale richiesto
- [ ] I principi sono applicabili al caso concreto
- [ ] Almeno una citazione è stata verificata con `/cite`

---

## Scenario 2: Redazione di un Parere Legale

**Difficoltà**: ⭐ Facile  
**Tempo**: 15 min

### Contesto
Un cliente chiede se può opporsi a un decreto ingiuntivo notificato ieri. Devi fornire una risposta rapida ma fondata.

### Obiettivo
Redigere un parere sintetico ma completo su termini, presupposti e probabilità di successo.

### Comandi

```
/briefing parere civile: opposizione a decreto ingiuntivo, termini, presupposti
```

```
/research Art. 643 c.p.c. opposizione termini
/research Art. 633 c.p.c. decreto ingiuntivo presupposti
```

```
/draft parere: opposizione decreto ingiuntivo, 3 pagine, tono professionale
```

### Output Atteso
Parere con:
- Analisi dei termini (art. 643 c.p.c. — 40 giorni dalla notifica)
- Presupposti dell'art. 633 c.p.c.
- Probabilità di successo
- Raccomandazioni operative

### Note di Verifica
- [ ] Il termine di 40 giorni è correttamente calcolato dalla data di notifica
- [ ] Sono indicati i presupposti dell'art. 633 c.p.c. (credito liquido ed esigibile)
- [ ] Le conclusioni sono operative ("Si consiglia di...", "Occorre verificare...")
- [ ] Il parere è stato verificato con `/validate`

---

## Scenario 3: Verifica di una Sentenza di Merito

**Difficoltà**: ⭐⭐ Medio  
**Tempo**: 20 min

### Contesto
Hai ricevuto una sentenza di primo grado e devi valutare se impugnare in appello.

### Obiettivo
Verificare la conformità della sentenza con la giurisprudenza di legittimità.

### Comandi

1. Analizza la sentenza:
```
/doc-analyze [sentenza.pdf]
```

2. Ricerca giurisprudenza sul principio contestato:
```
/research [principio di diritto contestato] Cassazione
```

3. Verifica le citazioni presenti nella sentenza:
```
/validate [sentenza.pdf]
```

4. Stress-test della motivazione:
```
/adversarial su motivazioni sentenza
```

### Output Atteso
Analisi con:
- Punti deboli della sentenza
- Giurisprudenza conforme/contraria
- Valutazione dell'impugnabilità
- Rischi e opportunità

### Note di Verifica
- [ ] Le citazioni nella sentenza sono state verificate
- [ ] La giurisprudenza trovata è aggiornata
- [ ] L'analisi avversariale ha evidenziato criticità reali
- [ ] La decisione di impugnare è fondata

---

## Scenario 4: Analisi Conformità Regionale

**Difficoltà**: ⭐⭐ Medio  
**Tempo**: 20 min

### Contesto
Devi redigere un contratto di appalto per un'opera pubblica in Toscana.

### Obiettivo
Verificare la conformità alla normativa regionale in materia di appalti e urbanistica.

### Comandi

```
/regionale Toscana appalti pubblici
/regionale Toscana urbanistica edilizia
```

```
/research legge regionale Toscana appalti pubblici
/research legge regionale Toscana urbanistica
```

```
/doc-analyze [bozza contratto]
```

### Output Atteso
- Elenco di norme regionali applicabili
- Eventuali discrepanze rilevate
- Raccomandazioni per l'adeguamento

### Note di Verifica
- [ ] Sono state ricercate norme aggiornate della Regione Toscana
- [ ] La bozza del contratto è stata analizzata
- [ ] Le discrepanze sono state evidenziate
- [ ] È stata verificata anche la normativa statale (D.Lgs. 50/2016)

---

## Scenario 5: Strategia Processuale

**Difficoltà**: ⭐⭐⭐ Avanzato  
**Tempo**: 30 min

### Contesto
Causa civile per risarcimento danno con elevato valore della lite e profili penali connessi (incidente stradale con lesioni gravi).

### Obiettivo
Valutare rischi e opportunità prima dell'udienza di merito.

### Comandi

```
/briefing strategia civile+penale: risarcimento danno con procedimento penale
```

```
/strategy risarcimento danno con procedimento penale connesso
```

```
/research art. 295 c.p.c. sospensione giudizio civile
/research quantum risarcimento prognosi riservata Cassazione
```

```
/adversarial su tesi risarcitoria
```

### Output Atteso
- Assessment dei rischi processuali (civili e penali)
- Valutazione della convenienza a sospendere il civile
- Stima del quantum
- Alternative settlement
- Raccomandazioni strategiche

### Note di Verifica
- [ ] Sono stati considerati entrambi i profili (civile e penale)
- [ ] L'art. 295 c.p.c. è stato analizzato correttamente
- [ ] L'analisi avversariale ha evidenziato rischi reali
- [ ] Le raccomandazioni sono operative

---

## Scenario 6: Traduzione di Documento Legale

**Difficoltà**: ⭐⭐ Medio  
**Tempo**: 15 min

### Contesto
Devi trasmettere un parere a un cliente straniero che non legge l'italiano.

### Obiettivo
Tradurre il parere in inglese preservando la terminologia giuridica.

### Comandi

```
/translate parere.md from italian to english legal
```

### Output Atteso
Testo tradotto con terminologia giuridica corretta:
- "Responsabilità civile" → "tort liability" o "civil liability" (a seconda del contesto)
- "Decreto ingiuntivo" → "injunction order" / "decree of payment"
- "Opposizione" → "opposition" / "challenge"

### Note di Verifica
- [ ] La terminologia giuridica è coerente
- [ ] Il tono è mantenuto (formale, professionale)
- [ ] Le citazioni in italiano sono state gestite appropriatamente
- [ ] Il testo è stato revisionato da un madrelingua (consigliato)

---

## Scenario 7: Controllo Citazioni in un Atto

**Difficoltà**: ⭐⭐ Medio  
**Tempo**: 20 min

### Contesto
Memoria di 15 pagine da presentare al Tribunale di Roma. Molte citazioni giurisprudenziali.

### Obiettivo
Validare tutte le citazioni prima della firma e della presentazione.

### Comandi

```
/validate memoria.md
```

Per approfondire una citazione sospetta:
```
/cite [citazione specifica]
```

### Output Atteso
Report con:
- Citazioni corrette (✓)
- Citazioni errate (✗) con indicazione dell'errore
- Formattazioni non uniformi
- Sentenze non trovate

### Note di Verifica
- [ ] Tutte le citazioni sono state analizzate
- [ ] Le citazioni errate sono state corrette manualmente
- [ ] Il formato è stato uniformato
- [ ] Il documento è stato verificato anche visivamente

---

## Scenario 8: Analisi Avversariale per Udienza

**Difficoltà**: ⭐⭐⭐ Avanzato  
**Tempo**: 25 min

### Contesto
Udienza imminente. Devi anticipare le contro-argomentazioni dell'avversario e preparare le repliche.

### Obiettivo
Stress-test della tua argomentazione e preparazione contro-repliche.

### Comandi

```
/adversarial su memoria difensiva
```

Per ogni contro-argomentazione forte:
```
/draft replica a [contro-argomentazione specifica]
```

```
/strategy udienza [data] [Tribunale] [materia]
```

### Output Atteso
- Elenco di contro-argomentazioni plausibili
- Valutazione della forza di ciascuna
- Bozze di repliche pronte
- Raccomandazioni per l'udienza

### Note di Verifica
- [ ] Le contro-argomentazioni sono plausibili
- [ ] Le repliche sono fondate giuridicamente
- [ ] La strategia per l'udienza è chiara
- [ ] Hai preparato anche un piano B

---

## ✅ Checklist Scenari

- [ ] Ho eseguito almeno 3 scenari completi
- [ ] So adattare i comandi al mio caso concreto
- [ ] Verifico sempre l'output con `/cite`, `/validate` o lettura personale
- [ ] So usare `/adversarial` per stress-test
- [ ] So combinare più comandi per casi complessi

---

> ➡️ **Prossimo passo**: [Parte 7: Collaborazione e Workflow di Studio](../08-collaboration/README.md)
