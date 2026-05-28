# Parte 1: Quick Start

> 🎯 **Obiettivo**: Installare BetterCallClaude Italia su Cowork Desktop e ottenere il primo risultato utile in 15 minuti.

---

## 📋 Prerequisiti

- Account Cowork Desktop attivo
- Accesso a Internet
- Nessuna competenza tecnica richiesta

---

## 1. Installazione del Plugin (5 min)

### Da Marketplace GitHub

1. Apri **Cowork Desktop**
2. Vai su **Personalizza** → **Sfoglia plugin** → **Personali** → **+** → **Aggiungi marketplace da GitHub**

```
┌─────────────────────────────────────────┐
│  Personalizza > Sfoglia plugin          │
│  > Personali > +                        │
│  > Aggiungi marketplace da GitHub       │
└─────────────────────────────────────────┘
```

3. Inserisci esattamente: `fedec65/bettercallclaude_italia`
4. Clicca **Sincronizza**
5. Clicca **Installa** sulla scheda **BetterCallClaude Italia**

> 💡 **Nota**: I server MCP si connettono automaticamente via HTTP. Nessuna configurazione manuale richiesta per i server remoti.

### Verifica dell'Installazione

Dopo l'installazione, digita:

```
/privacy
```

Dovresti vedere una risposta che conferma il livello di privacy attivo e lo stato dei server MCP.

---

## 2. Prima Verifica di una Citazione (4 min)

Una volta installato, prova il tuo primo comando. Verificheremo una sentenza nota della Cassazione:

```
/cite Cass. civ., Sez. III, sent. 15 gennaio 2021, n. 946
```

**Cosa succede**:
- Il plugin interroga il MCP server Cassazione
- Verifica l'esistenza della sentenza nel database
- Mostra il formato corretto della citazione
- Fornisce un estratto del principio di diritto

**Output atteso** (formato indicativo):
```
✓ Citazione verificata
Organo: Corte di Cassazione, Sezione III Civile
Data: 15 gennaio 2021
Numero: 946
Materia: Responsabilità civile — danno da circolazione stradale
Principio: [Estratto del principio di diritto]
```

> ⚠️ **Nota**: Se la sentenza specifica non è disponibile, prova con un'altra citazione nota o usa `/research` per trovarne una.

---

## 3. Prima Ricerca Legale (4 min)

Prova una ricerca su un articolo fondamentale del Codice Civile:

```
/research Art. 2043 c.c.
```

**Cosa succede**:
- Ricerca dell'art. 2043 c.c. (responsabilità civile) nei database integrati
- Estratto del testo normativo
- Riferimenti alla giurisprudenza di legittimità
- Collegamenti a sentenze della Cassazione

**Output atteso**:
```
Art. 2043 c.c. — Risarcimento del danno
"Chiunque cagiona ad altri un danno ingiusto..."

Giurisprudenza collegata:
- Cass. civ., Sez. III, ...
- Cass. civ., Sez. II, ...
```

**Prova una ricerca più specifica**:
```
/research responsabilità medica prova libera Cassazione
```

---

## 4. Configurazione del Workspace (2 min)

Imposta il tuo ambiente di lavoro per i prossimi esercizi:

1. Crea una cartella di progetto nel tuo workspace Cowork:
   ```
   /progetto-tutorial-bcc
   ```

2. Verifica la modalità privacy:
   ```
   /privacy
   ```

3. Se stai lavorando con dati reali (anche in questo tutorial usa dati anonimizzati), considera di attivare la modalità **Rigorosa**:
   ```
   /privacy rigorosa
   ```

---

## ✅ Checklist Quick Start

- [ ] Plugin installato da marketplace (`fedec65/bettercallclaude_italia`)
- [ ] Primo comando `/cite` eseguito con successo
- [ ] Primo comando `/research` eseguito con successo
- [ ] Modalità privacy verificata con `/privacy`
- [ ] Workspace configurato con cartella di progetto

---

## 🆘 Problemi?

| Problema | Soluzione |
|---|---|
| Il plugin non appare nel marketplace | Verifica di aver scritto correttamente `fedec65/bettercallclaude_italia` |
| `/cite` non trova la sentenza | Prova con un'altra citazione o usa `/research` |
| `/privacy` non risponde | Verifica che il plugin sia installato e aggiornato |
| Nessuna connessione ai server | Controlla la connessione Internet e riavvia Cowork Desktop |

---

> ➡️ **Prossimo passo**: [Aggiornamento Plugin](aggiornamento.md) o vai direttamente a [Parte 2: Comprendere l'Assistente AI](../02-understanding-ai/README.md)
