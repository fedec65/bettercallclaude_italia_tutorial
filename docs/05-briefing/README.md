# Parte 4: Fase di Briefing Avanzata

> 🎯 **Obiettivo**: Strutturare quesiti complessi con pannelli specialistici e template pronti all'uso.
> ⏱️ **Tempo**: 1-2 ore (con esercizi)

---

## Perché il Briefing è la Fase Più Importante

Un briefing cattivo produce un output cattivo — indipendentemente da quanto sia potente l'AI. Il briefing è il momento in cui **traduci il problema del cliente in un quesito giuridico strutturato**.

### La Regola del 80/20

- **80% del risultato** dipende dalla qualità del briefing
- **20% del risultato** dipende dalla qualità dell'AI

---

## Struttura di un Quesito Complesso

Ogni briefing efficace include 6 elementi:

```
┌─────────────────────────────────────────────────┐
│  1. OGGETTO     → Cosa devo ottenere?           │
│  2. MATERIA     → Area giuridica                │
│  3. FATTO       → Contesto essenziale           │
│  4. QUESITI     → Domande specifiche            │
│  5. OUTPUT      → Formato, lunghezza, tono      │
│  6. VINCOLI     → Tempi, normativa, giurispr.   │
└─────────────────────────────────────────────────┘
```

---

## Pannelli Specialistici

BetterCallClaude Italia attiva automaticamente l'agente specializzato in base alla materia indicata. Tuttavia, puoi specificare esplicitamente il pannello per casi trasversali.

### Civile

| Specializzazione | Esempi di Quesiti |
|---|---|
| Contrattualistica | Validità, interpretazione, risoluzione, clausole penali |
| Responsabilità civile | Danno ingiusto, danno da circolazione, responsabilità medica |
| Famiglia e successioni | Divorzio, affidamento, eredità, legittima |
| Proprietà e diritti reali | Usucapione, confini, servitù, condominio |
| Esecuzione | Pignoramento, sospensione, opposizioni |

### Penale

| Specializzazione | Esempi di Quesiti |
|---|---|
| Difesa penale | Reati contro il patrimonio, la persona, l'amministrazione |
| Diritto penale dell'economia | Reati tributari, bancari, societari |
| Procedure speciali | Patteggiamento, giudizio abbreviato, messa alla prova |
| Esecuzione penale | Detenzione domiciliare, semilibertà, liberazione anticipata |

### Amministrativo

| Specializzazione | Esempi di Quesiti |
|---|---|
| Appalti pubblici | Gare, anomalie, ricorsi al TAR, esclusioni |
| Urbanistica e edilizia | Permessi di costruire, varianti, sanatorie |
| Sanità e welfare | Ricorsi per prestazioni, responsabilità sanitaria |
| Enti locali | Atti del Comune, servizi pubblici locali |

### Tributario

| Specializzazione | Esempi di Quesiti |
|---|---|
| Contenzioso tributario | Ricorsi alla Commissione, accertamenti, sanzioni |
| Accertamento | Accertamenti sintetici, analitici, induttivi |
| Riscossione | Rottamazione, pace fiscale, pignoramenti |

### Lavoro

| Specializzazione | Esempi di Quesiti |
|---|---|
| Licenziamenti | Giusta causa, giustificato motivo, reintegra |
| Rapporto di lavoro | Trasformazione, distacco, somministrazione |
| Sicurezza | Infortuni, D.Lgs. 81/2008, responsabilità |

---

## Template di Briefing Pronti all'Uso

### Template: Parere Legale

```markdown
## Oggetto
Parere su [argomento specifico]

## Materia
[Area giuridica, es. Diritto civile — Responsabilità civile]

## Contesto Fattuale
[Anonimizzato, essenziale. Max 10 righe.]

## Quesiti
1. [Primo quesito giuridico specifico]
2. [Secondo quesito giuridico specifico]
3. [Eventuale quesito accessorio]

## Output Atteso
Parere strutturato di [N] pagine con:
- Analisi normativa
- Analisi giurisprudenziale
- Conclusioni operative

## Normativa di Riferimento
- [Codice/legge nota, es. Art. 2043 c.c.]
- [Eventuale legge speciale]

## Giurisprudenza Specifica (se nota)
- [Sentenza rilevante]
```

### Template: Memoria Difensiva

```markdown
## Oggetto
Memoria in [procedimento, es. opposizione a decreto ingiuntivo]

## Parti
- [Mandante, anonimizzato]
- [Controparte, anonimizzata]

## Fase Processuale
[Es. primo grado, appello, Cassazione]

## Tesi Avversaria
[Sintesi della tesi da confutare, max 5 righe]

## Quesiti / Motivi
1. [Primo motivo/punto debole avversario]
2. [Secondo motivo/forza del cliente]
3. [Eventuale motivo accessorio]

## Output Atteso
Memoria di [N] pagine, tono [formale/assertivo/tecnico]

## Documenti Allegati
- [Documento 1]
- [Documento 2]
```

### Template: Ricorso in Cassazione

```markdown
## Oggetto
Ricorso per cassazione contro sentenza [organo] n. [numero]

## Materia
[Area giuridica]

## Procedimento di Merito
- [Primo grado: esito]
- [Appello: esito]

## Motivi di Impugnazione
1. [Violazione di legge, art. 360 c.p.c., n. 3]
2. [Violazione di legge, art. 360 c.p.c., n. 5]

## Quesiti
1. Il motivo è manifestamente fondato?
2. Qual è la giurisprudenza conforme della Cassazione?
3. Quali sono i rischi di inammissibilità?

## Output Atteso
Parere di fattibilità + eventuale bozza di ricorso
```

---

## Esempio Completo: Causa di Risarcimento con Profili Penali

**Contesto**: Incidente stradale con lesioni gravi, aperta procedura penale.

**Briefing strutturato**:
```markdown
## Oggetto
Parere civile e penale su risarcimento danno con procedimento penale in corso

## Materia
Diritto civile (responsabilità civile) + Diritto penale (lesioni colpose)

## Contesto Fattuale
X (conducente veicolo A) ha investito Y (pedone) in data ...
Procedimento penale n. ... pendente presso il Tribunale di ...
Y ha riportato lesioni guaribili in 40 giorni + prognosi riservata

## Quesiti
1. Sospensione del giudizio civile ex art. 295 c.p.c. è obbligatoria o facoltativa?
2. Quantum del risarcimento con prognosi riservata — come quantificare?
3. Ricorribilità del risarcimento del danno morale in presenza di procedimento penale?
4. Strategia processuale: attendere il penale o proseguire nel civile?

## Output Atteso
Parere di 4-5 pagine con analisi civile e penale, conclusioni operative

## Normativa di Riferimento
- Art. 2043 c.c.
- Art. 2054 c.c.
- Art. 295 c.p.c.
- Art. 582 c.p. (lesioni personali)
```

**Comando per attivare il briefing**:
```
/briefing parere civile+penale: risarcimento danno con procedimento penale in corso
```

**Successivi**:
```
/research art. 295 c.p.c. sospensione giudizio civile Cassazione
/research risarcimento danno morale procedimento penale Cassazione
/strategy risarcimento danno con procedimento penale connesso
```

---

## Casi Transversali: Come Usare Più Pannelli

Quando un caso coinvolge più materie, usa il simbolo `+` nel briefing:

```
/briefing parere civile+tributario: responsabilità amministratori e accertamento fiscale
```

Oppure struttura il briefing in sezioni separate per materia.

---

## ✅ Checklist Briefing Avanzato

- [ ] So strutturare un briefing con i 6 elementi essenziali
- [ ] So scegliere il pannello specialistico corretto
- [ ] So usare i template per i quesiti ricorrenti
- [ ] So gestire casi trasversali (civile+penale, tributario+societario, ecc.)
- [ ] So bilanciare dettaglio e sintesi nel contesto fattuale

---

> ➡️ **Prossimo passo**: [Parte 5: Workflow Multi-Step](../06-workflows/README.md)
