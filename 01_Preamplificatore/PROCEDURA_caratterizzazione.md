# Caratterizzazione dei 25 MMBFJ201 — IDSS e Vp

Scopo: misurare i due parametri che definiscono ogni JFET, aggiornare il modello LTspice con dati reali, e ottenere la distribuzione statistica del lotto.

**Tempo stimato:** un'ora per 25 pezzi, una volta preso il ritmo.
**Foglio dati:** `Caratterizzazione_JFET.xlsx` — inserisci due numeri per pezzo, il resto lo calcola da solo.

---

## Perché queste due grandezze

Un JFET in saturazione segue

$$I_D = \beta\,(V_{GS} - V_p)^2$$

Due parametri, quindi bastano due misure indipendenti. Il datasheet li dà come:

- **IDSS** — la corrente di drain quando $V_{GS} = 0$, cioè il canale completamente aperto
- **Vp** (o VTO) — la tensione gate-source che chiude il canale

Da questi ricavi $\beta = I_{DSS}/V_p^2$, che è il parametro `BETA` del modello SPICE.

Il catalogo onsemi dà **IDSS 0.2–1.0 mA** e **Vp −0.4/−1.0 V**: una dispersione di 5:1. È esattamente questa che il tuo circuito deve tollerare, e misurarla è la prova sperimentale che lo fa.

---

## Il circuito

Una sola configurazione, un solo ponticello da spostare.

```
            +9V
             │
            R_D  1 kΩ
             │
             ├──── D
    G ───────┤ J1          gate a massa
             ├──── S
             │
            R_S  2.2 kΩ ←── ponticello in parallelo
             │
            GND
```

**Misura A — ponticello CHIUSO** (R_S cortocircuitata, source a massa)
Il gate è a massa e il source pure, quindi $V_{GS} = 0$: la corrente che scorre **è IDSS**.
Metti i puntali **ai capi di R_D** e leggi.

**Misura B — ponticello APERTO** (R_S in circuito)
Ora la corrente in R_S alza il source, quindi $V_{GS} = -V_S$ diventa negativa e la corrente cala fino a un equilibrio.
Metti il puntale nero a massa e il rosso **sul source**, e leggi.

### Perché R_D = 1 kΩ

Con IDSS fra 0.2 e 1.0 mA, la caduta su 1 kΩ va da 200 mV a 1 V: risoluzione ottima su qualunque multimetro. E c'è un vantaggio pratico: **la lettura in volt è direttamente IDSS in milliampere.** Leggi 0.612 V → IDSS = 0.612 mA.

Il Vds resta comunque sopra 8 V, ben oltre il |Vp| massimo di 1 V, quindi il JFET è saldamente in saturazione ed è lì che la formula vale.

### Perché R_S = 2.2 kΩ

Porta il rapporto $I_D/I_{DSS}$ fra **0.23 e 0.36** su tutto lo spread. È la zona di massima precisione: se il rapporto fosse vicino a 1 o vicino a 0 il calcolo di Vp diventerebbe mal condizionato.

---

## Le formule

| grandezza | formula |
|---|---|
| IDSS [mA] | $V(R_D)_{[mV]} / R_D$ |
| Id [mA] | $V_S{}_{[mV]} / R_S$ |
| Vgs [V] | $-V_S / 1000$ |
| **Vp [V]** | $V_{GS} \big/ \left(1 - \sqrt{I_D/I_{DSS}}\right)$ |
| **BETA [mA/V²]** | $I_{DSS} / V_p^2$ |

La formula di Vp esce invertendo $I_D = I_{DSS}(1 - V_{GS}/V_p)^2$.

**Proprietà utile:** in nessuna delle due formule compare la tensione della pila. Il metodo è **insensibile allo stato di carica della batteria** — basta che ci sia abbastanza tensione da tenere il JFET in saturazione.

### Quanto sono precise

| errore introdotto | effetto su Vp |
|---|---|
| 1 mV di errore sulla lettura di Vs | 0.44 % |
| 1 % di errore su IDSS | 0.51 % |

Con un multimetro decente stai sotto l'1 % su Vp. Più che sufficiente, visto che la dispersione fra esemplari è del 250 %.

---

## Procedura operativa

### Preparazione (una volta sola)

1. **Misura le due resistenze col multimetro** e scrivi i valori reali nel foglio (celle gialle B5 e B6). Non usare il valore nominale: una 1 kΩ al 5 % può stare a 1050 Ω, e quell'errore finisce dritto su IDSS.
2. Monta il circuito sulla breadboard. Il JFET va in uno zoccolo o con i piedini dell'adattatore, così lo cambi senza saldare.
3. Prepara il ponticello su R_S: un cavetto corto che infili e sfili.
4. Etichetta 25 bustine da 1 a 25.

### Per ogni pezzo

1. Inserisci il JFET (attenzione al verso: G, D, S come li hai identificati)
2. **Ponticello chiuso** → misura ai capi di R_D → annota nella colonna **B**
3. **Ponticello aperto** → misura sul source → annota nella colonna **C**
4. Guarda la colonna **Verifica**: se dice OK, il pezzo va in bustina col suo numero
5. Passa al successivo

Il foglio calcola IDSS, Id, Vgs, Vp e BETA da solo.

---

## Controlli anti-contraffazione

La colonna **Verifica** segnala automaticamente:

| segnalazione | significato |
|---|---|
| `IDSS fuori catalogo` | fuori da 0.15–1.2 mA |
| `Vp fuori catalogo` | fuori da −1.2/−0.3 V |
| `rapporto anomalo` | Id/IDSS fuori da 0.05–0.6 |
| `ricontrolla` | il calcolo non converge — quasi sempre uno dei due valori è sbagliato |

Oltre a questo, due segnali da valutare a occhio sull'intero lotto:

**Se qualche pezzo dà corrente nulla o assurda**, non è un J201. Un BJT rimarcato, con base e emettitore a massa, non conduce.

**Se tutti e 25 danno valori quasi identici**, insospettisciti. Un lotto vero mostra una dispersione di qualche punto percentuale — provengono dalla stessa fetta di silicio ma non sono cloni. Valori tutti uguali alla terza cifra suggeriscono che qualcuno abbia "selezionato" o, peggio, che non siano JFET.

---

## Aggiornare il modello LTspice

In fondo al foglio trovi due righe già formattate, pronte da copiare. Sostituiscono quelle attuali nello schematico:

```
.param vto=table(k,1,<Vp meno negativo>,2,<media>,3,<Vp piu' negativo>)
.param bet=table(k,1,<BETA corrisp.>,2,<BETA media>,3,<BETA corrisp.>m)
```

Da quel momento `.step param k list 1 2 3` non simula più i limiti di catalogo ma **i tuoi tre esemplari reali**: il più debole, il medio, il più forte del lotto che hai in mano.

Rilancia `.op` e confronta con le tensioni che misurerai sul circuito montato. Se tornano entro qualche percento, il modello è validato sul tuo hardware e da lì in poi ogni simulazione successiva vale di più.

---

## Cosa ne esce per la tesi

**Un istogramma di IDSS e Vp su 25 campioni.** È un dato sperimentale tuo, non una citazione di datasheet.

**La dimostrazione quantitativa della robustezza del progetto.** Prendi il Vp minimo e massimo misurati, li metti in `.step`, e mostri che il guadagno varia di un decimo di dB. È la stessa affermazione che facevi prima con i limiti di catalogo, ma ora sostenuta da misure.

**La validazione del modello.** Confronto fra `.op` simulato con i tuoi parametri e le tensioni misurate sul circuito reale, per tre esemplari diversi.

Sono tre figure e una tabella che si scrivono quasi da sole, e coprono un paragrafo intero del capitolo sperimentale.

---

## Nota sul foglio di calcolo

Le formule usano solo funzioni standard (IF, COUNT, MIN, MAX, AVERAGE, STDEV, SQRT, INDEX, MATCH, IFERROR, TEXT) e sono state verificate numericamente. La riga 12 è un **esempio** con valori realistici: cancellala quando inizi, oppure ignorala — non entra nelle statistiche, che partono dalla riga 13.

Quando apri il file, controlla che la riga di esempio mostri IDSS 0.612 mA, Vp −0.702 V, BETA 1.243 mA/V². Se vedi celle vuote, apri e risalva una volta per far ricalcolare le formule.
