# Troubleshooting & FAQ

> Quando qualcosa non funziona come previsto.

---

## Problemi di Connessione

### Il plugin non si connette ai MCP server

**Sintomo**: Comandi che restituiscono errore di connessione.

**Soluzione**:
1. Verifica la connessione Internet
2. Riavvia Cowork Desktop
3. Verifica che il plugin sia aggiornato: `Personalizza` → `Plugin installati`
4. Se persiste, reinstalla il plugin da marketplace

---

## Problemi di Ricerca

### La ricerca non trova risultati

**Sintomo**: `/research` restituisce elenco vuoto.

**Soluzione**:
1. Verifica la correttezza dell'articolo citato (es. `Art. 2043 c.c.`)
2. Allarga i criteri: rimuovi filtri troppo restrittivi
3. Usa termini in italiano
4. Prova con sinonimi o formulazioni alternative

### La citazione non viene trovata

**Sintomo**: `/cite` dice che la sentenza non esiste.

**Soluzione**:
1. Verifica il numero e la data
2. Controlla che la Sezione sia corretta (es. `Sez. III` per diritto civile)
3. Verifica che l'organo sia indicato correttamente (`Cass. civ.`, `Cass. pen.`, `Corte Cost.`)

---

## Problemi di Privacy

### Non sono sicuro della modalità privacy

**Sintomo**: Dubbi su quali dati vengono trasmessi.

**Soluzione**:
1. Digita `/privacy` per vedere il livello attivo
2. Se necessario, attiva la modalità `rigorosa`
3. In modalità `rigorosa`, nessun testo viene trasmesso — solo metadati

---

## Problemi di Output

### L'output è troppo generico

**Sintomo**: La risposta sembra generica o non specifica per il diritto italiano.

**Soluzione**:
1. Usa `/refine` per affinare il quesito
2. Specifica la materia e il contesto normativo
3. Usa `/statale` o `/regionale` per ancorare l'analisi al diritto italiano
4. Fornisci documenti di riferimento con `/doc-analyze`

### Le citazioni generate sembrano inventate

**Sintomo**: Citazioni che non corrispondono a sentenze reali.

**Soluzione**:
1. **Non fidarti ciecamente**: verifica sempre con `/cite`
2. Usa `/validate` sui documenti finali
3. Ricerca autonomamente le sentenze su database ufficiali
4. Ricorda: l'AI può "allucinare" citazioni — la verifica è sempre umana

---

## Domande Frequenti (FAQ)

### Devo avere competenze tecniche per usare il plugin?

No. Il tutorial è pensato per utenti non-tecnici. Se sai usare Cowork Desktop, puoi usare BetterCallClaude Italia.

### I miei dati sono al sicuro?

Il plugin include protezione del segreto professionale. Verifica sempre con `/privacy` e usa la modalità più restrittiva per i dati sensibili.

### Posso usare il plugin per qualsiasi materia giuridica?

Sì, con i pannelli specialistici per civile, penale, amministrativo, tributario e lavoro.

### L'AI sostituisce l'avvocato?

No. L'AI è uno strumento di supporto. La valutazione professionale, la verifica delle fonti e la responsabilità finale restano sempre dell'avvocato.

### Posso condividere i workflow con il mio studio?

Sì. Salva i workflow in file `.md` e condividili nella cartella `templates/condivisi/` del workspace.

---

> ⬆️ [Torna ai Riferimenti](README.md)
