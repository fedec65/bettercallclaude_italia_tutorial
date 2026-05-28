# Riferimento Comandi

> Elenco completo dei comandi con descrizione, parametri ed esempi pratici.

---

## `/cite` — Verifica Citazione

**Descrizione**: Verifica l'esistenza e la correttezza di una citazione giurisprudenziale italiana.

**Sintassi**:
```
/cite [organo], [sezione], [data], [numero]
```

**Esempi**:
```
/cite Cass. civ., Sez. III, sent. 15 marzo 2023, n. 7654
/cite Cass. pen., Sez. IV, 10/01/2024, n. 12345
/cite Corte Cost., sent. 25 luglio 2022, n. 156
```

**Output**: Conferma/esistenza, formato corretto, estratto principio di diritto.

---

## `/research` — Ricerca Legale

**Descrizione**: Ricerca normativa o giurisprudenziale su database italiani.

**Sintassi**:
```
/research [argomento/articolo] [filtri opzionali]
```

**Esempi**:
```
/research Art. 2043 c.c.
/research responsabilità medica prova libera Cassazione 2020-2024
/research art. 96 d.lgs. 50/2016 appalti pubblici
```

**Output**: Elenchi di norme o sentenze rilevanti con estratti.

---

## `/draft` — Redazione Atti

**Descrizione**: Genera bozze di atti legali.

**Sintassi**:
```
/draft [tipo atto]: [specifiche]
```

**Esempi**:
```
/draft parere: responsabilità civile, 3 pagine
/draft memoria difensiva: opposizione decreto ingiuntivo
/draft contratto: locazione commerciale
```

**Output**: Bozza strutturata pronta per revisione.

---

## `/adversarial` — Analisi Avversariale

**Descrizione**: Stress-test dell'argomentazione dal punto di vista contrario.

**Sintassi**:
```
/adversarial [su documento o argomento]
```

**Esempi**:
```
/adversarial
/adversarial su memoria difensiva
```

**Output**: Contro-argomentazioni e debolezze evidenziate.

---

## `/strategy` — Strategia di Causa

**Descrizione**: Valuta rischi e opportunità processuali.

**Sintassi**:
```
/strategy [contesto]
```

**Esempi**:
```
/strategy risarcimento danno con procedimento penale connesso
/strategy opposizione a decreto ingiuntivo
```

**Output**: Assessment rischi/opportunità, raccomandazioni.

---

## `/validate` — Validazione Citazioni

**Descrizione**: Verifica in blocco le citazioni in un documento.

**Sintassi**:
```
/validate [file]
```

**Esempi**:
```
/validate memoria.md
```

**Output**: Report con citazioni corrette/errate/formato.

---

## `/doc-analyze` — Analisi Documento

**Descrizione**: Analizza un documento per clausole, profili critici, struttura.

**Sintassi**:
```
/doc-analyze [file]
```

**Esempi**:
```
/doc-analyze sentenza.pdf
/doc-analyze contratto.md
```

**Output**: Analisi strutturata del documento.

---

## `/translate` — Traduzione

**Descrizione**: Traduce documenti legali preservando terminologia.

**Sintassi**:
```
/translate [file] from [lingua] to [lingua] [legal]
```

**Esempi**:
```
/translate parere.md from italian to english legal
/translate contratto.md to french
```

**Output**: Testo tradotto con terminologia giuridica corretta.

---

## `/refine` — Affinamento Query

**Descrizione**: Trasforma una domanda vaga in un prompt strutturato.

**Sintassi**:
```
/refine [quesito]
```

**Esempi**:
```
/refine Il mio cliente vuole sapere se può vincere la causa
```

**Output**: Prompt strutturato e ottimizzato.

---

## `/statale` — Analisi Diritto Statale

**Descrizione**: Analisi sotto il profilo del diritto statale.

**Sintassi**:
```
/statale [argomento]
```

**Esempi**:
```
/statale responsabilità civile
/statale art. 2621 c.c. responsabilità amministratori
```

**Output**: Analisi con riferimenti a normativa statale.

---

## `/regionale` — Analisi Diritto Regionale

**Descrizione**: Analisi sotto il profilo del diritto di una regione specifica.

**Sintassi**:
```
/regionale [Regione] [argomento]
```

**Esempi**:
```
/regionale Toscana edilizia
/regionale Lombardia appalti pubblici
```

**Output**: Analisi con riferimenti a normativa regionale.

---

## `/legal` — Gateway Intelligente

**Descrizione**: Routing automatico al workflow ottimale.

**Sintassi**:
```
/legal [quesito]
```

**Esempi**:
```
/legal Devo scrivere una memoria per il Tribunale di Roma
```

**Output**: Percorso consigliato e comandi suggeriti.

---

## `/legal-5step` — Pipeline Completa

**Descrizione**: Esegue l'intero workflow a 5 fasi in un unico comando.

**Sintassi**:
```
/legal-5step [quesito]
```

**Esempi**:
```
/legal-5step Parere su opposizione a decreto ingiuntivo
```

**Output**: Documento finale attraverso tutte le 5 fasi.

---

## `/privacy` — Controllo Privacy

**Descrizione**: Verifica e gestisce la modalità privacy.

**Sintassi**:
```
/privacy
/privacy [livello]
```

**Esempi**:
```
/privacy
/privacy rigorosa
```

**Output**: Livello attuale, dati trasmessi, opzioni di cambio.

---

## `/briefing` — Avvio Briefing

**Descrizione**: Struttura un quesito complesso per l'elaborazione.

**Sintassi**:
```
/briefing [tipo] [materia]: [descrizione]
```

**Esempi**:
```
/briefing parere civile: responsabilità medica
/briefing memoria penale: difesa per reati tributari
```

**Output**: Struttura del briefing e prossimi passi consigliati.

---

> ⬆️ [Torna ai Riferimenti](README.md)
