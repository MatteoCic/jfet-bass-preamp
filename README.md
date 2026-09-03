# Preamplificatore a JFET per basso elettrico
Stadio d'ingresso a J201 progettato per massima linearità. Calcolo, simulazione e circuito montato concordano entro lo 0.35 %.

<p align="center">
  <img src="01_Preamplificatore/step_spread.png" width="820"><br>
  <em>Panoramica — Risposta in frequenza su tre esemplari di J201
  agli estremi della dispersione di catalogo (IDSS 0.2 / 0.6 / 1.0 mA).</em>
</p>

## Cos'è

Il progetto complessivo è un pedale preamplificatore per basso con carattere valvolare, equalizzatore Baxandall a tre bande e uscita verso un DSP. L'architettura è ibrida: la non linearità di tipo valvolare viene modellata in digitale, mentre la catena analogica è progettata per la massima fedeltà.

Questo blocco deve alterare il segnale del basso il meno possibile. Se lo stadio d'ingresso introducesse una distorsione propria, non sarebbe più possibile distinguere il comportamento del modello digitale dai difetti del circuito. Il confronto fra i due, che è l'oggetto del lavoro, perderebbe significato. Tutta la parte relativa a distorsione, simulazione di cassa ed eventuale applicazione di effetti verrà gestita per ultima dal DSP.

Un pickup passivo non è un generatore ideale: è un'induttanza di 2÷5 H in serie a 5÷15 kΩ che, con la capacità del cavo, risuona fra 2 e 4 kHz. Caricarla con un'impedenza bassa smorza quella risonanza e altera il timbro prima che il segnale raggiunga qualsiasi stadio successivo. Questo blocco si occupa quindi solo della trasformazione d'impedenza. Con lo 0.3 % di seconda armonica ai livelli tipici di un basso passivo, il contributo dello stadio resta due ordini di grandezza sotto la distorsione che verrà introdotta a valle.

## Specifiche

| grandezza | valore |
|---|---|
| Impedenza d'ingresso | 2.2 MΩ |
| Impedenza d'uscita | 6.7 kΩ |
| Guadagno (carico 100 kΩ) | 1.61 × — 4.10 dB |
| Clipping in ingresso | 1.96 Vpk |
| THD (H2) a 300 mVpk | 0.305 % |
| THD (H3) a 300 mVpk | 0.0101 % |
| Rumore riferito all'ingresso | 17.3 nV/√Hz |
| SNR con 300 mVpk | 99 dB |
| Banda | 0.7 Hz – 330 kHz |
| Alimentazione | 9 V, 0.51 mA |

## Schema

<p align="center">
  <img src="01_Preamplificatore/schematico.png" width="820"><br>
  <em>Stadio d'ingresso: common source con J201, polarizzazione a partitore bypassato e degenerazione di source.</em>
</p>

**Polarizzazione del gate**. `R_G1`/`R_G2` portano il gate a 1.58 V, e `C_BIAS` li cortocircuita in alternata. È quel condensatore a permettere di avere sia una polarizzazione stabile sia 2.2 MΩ d'impedenza d'ingresso: senza, il segnale vedrebbe gli 82 kΩ del partitore.

**`Rs` non bypassata**. È la scelta che caratterizza lo stadio. La degenerazione porta il guadagno verso `Rd`/`Rs`, fissato da due resistenze all'1 % invece che dal semiconduttore, e riduce la distorsione di $F^2$.

**`Rload`**. Non è un componente reale: rappresenta il potenziometro di volume dello stadio successivo. Serve a simulare con il carico corretto, ed è il motivo per cui il guadagno è 4.10 dB e non 4.75.

- Documentazione tecnica completa: [`01_Preamplificatore/README.md`](01_Preamplificatore/README.md)
- Distinta componenti: [`COMPONENTI.md`](01_Preamplificatore/COMPONENTI.md)

---

## Da dove viene la distorsione

Il JFET in saturazione segue $I_D = \beta (V_{GS} - V_p)^2$. Sviluppando attorno al punto di lavoro, lo sviluppo si ferma al secondo ordine — perché la funzione è già un polinomio di secondo grado. Una legge quadratica pura produce quindi una sola armonica: la seconda.

Generalizzando a $i = K x^{n}$, il coefficiente di terzo ordine contiene il fattore $(n-1)(n-2)$, che per $n = 2$ si annulla.

$$\frac{H_2}{H_1} = (n-1) \frac{A}{4X} \qquad \frac{H_3}{H_1} = \frac{(n-1)(n-2)}{24}\left(\frac{A}{X}\right)^{2}$$

Eppure H3 c'è: 0.00995 % a 300 mVpk. E cresce col quadrato dell'ampiezza — 0.00117 / 0.00995 / 0.1214 per 0.1, 0.3 e 1.0 V, cioè ×8.5 e ×12.2 contro ×9 e ×11.1 previsti. Non è rumore, è un meccanismo vero che il modello ideale non descrive.

Due contributi, entrambi assenti dalla quadratica pura.

`Rs` non bypassata chiude un anello: la seconda armonica sviluppata ai suoi capi torna sul $V_{GS}$ e si mescola con la fondamentale. Il prodotto di una componente a $\omega$ con una a $2\omega$ genera $3\omega$. La retroazione attorno a una non linearità di secondo ordine crea prodotti di terzo ordine che nel dispositivo nudo non esistevano.

Il secondo contributo è `LAMBDA`, la modulazione di canale:

$$I_D = \beta (V_{GS}-V_p)^2 (1 + \lambda V_{DS})$$

Siccome $v_{ds} \approx -A_v v_{gs}$, quel prodotto contiene un termine cubico:

$$I_D \propto v_{gs}^2 (1 - \lambda A_v v_{gs}) = v_{gs}^2 - \lambda A_v v_{gs}^3$$

Il termine in $v_{gs}^3$ è proporzionale al guadagno: cresce quando lo stadio amplifica di più.

Bypassando `Rs` con 100 µF si toglie l'anello. Previsione: guadagno $\times F = 6.12$, seconda armonica $\times F^2 = 38$.

| | degenerato | bypassato | rapporto |
|---|---|---|---|
| guadagno | 1.604 | 9.819 | **×6.12** |
| H2 (0.1 V) | 0.1000 % | 3.812 % | **×38.1** |
| H2/H3 | 85 | 357 | |

<p align="center">
  <img src="01_Preamplificatore/clipping.png" width="820"><br>
  <em>Saturazione asimmetrica con <code>Rs</code> bypassata e 1 Vpk in ingresso:
  H2 = 40.5 %, H3 = 4.5 %, rapporto 9:1.</em>
</p>

---

## Risultati

### Validazione del modello

Ogni grandezza è stata prima calcolata a mano e poi verificata in LTspice.

| grandezza | calcolo | LTspice | scarto |
|---|---|---|---|
| V(gate) | 1.579 V | 1.57896 V | 0.003 % |
| V(source) | 1.641 V | 1.64369 V | 0.16 % |
| V(drain) | 5.618 V | 5.61301 V | 0.09 % |
| Corrente di riposo | 0.497 mA | 0.498087 mA | 0.2 % |
| Guadagno | 4.10 dB | 4.10 dB | — |

### Distorsione

Leggi di scala verificate in simulazione: H2 cresce linearmente con l'ampiezza, H3 col quadrato. Il confronto con la misura sul circuito montato è più avanti.

| ampiezza | H2 misurata | H2 prevista | H3 misurata | H3 prevista |
|---|---|---|---|---|
| 0.1 V | 0.1000 % | 0.102 % | 0.00117 % | 0.0011 % |
| 0.3 V | 0.3016 % | 0.305 % | 0.00995 % | 0.0101 % |
| 1.0 V | 1.067 % | 1.018 % | 0.1214 % | 0.1237 % |

Formula di progetto: $H_2/H_1 = A / (4 V_{ov} F^2)$ con $F = 1 + g_m R_s$

Non contano i valori assoluti, contano gli esponenti: triplicando l'ampiezza H2 triplica e H3 cresce di nove volte. Le leggi di scala previste dallo sviluppo in serie si ritrovano nella simulazione entro il 7 %.

### Insensibilità alla dispersione del componente

Il J201 ha una dispersione di catalogo di 5:1 su IDSS. Il circuito la assorbe:

| IDSS | Vp | Id | V(drain) | guadagno |
|---|---|---|---|---|
| 0.20 mA | −0.40 V | 0.423 mA | 6.12 V | 4.64 dB |
| 0.60 mA | −0.70 V | 0.497 mA | 5.62 V | 4.74 dB |
| 1.00 mA | −1.00 V | 0.556 mA | 5.22 V | 4.67 dB |

Il merito è della degenerazione di source. Con $g_m R_s \gg 1$ il guadagno tende a `Rd`/`Rs`, cioè è fissato da due resistenze all'1 % anziché dal semiconduttore. Il circuito non richiede né trimmer di taratura né selezione dei componenti.

<p align="center">
  <img src="01_Preamplificatore/step_dettaglio.png" width="820"><br>
  <em>Dettaglio della banda passante, scala verticale espansa a 0.2 dB di fondo scala.
  Guadagno 4.024 / 4.037 / 4.113 dB — dispersione totale 0.089 dB.</em>
</p>

### Verifica sul circuito montato

Tre esemplari agli estremi e al centro del lotto, montati e misurati uno per uno.

| grandezza | previsto | misurato |
|---|---|---|
| Punto di lavoro, 3 esemplari | — | entro **0.34 %** |
| Guadagno, pezzo 6 | 3.86 dB | **3.81 – 3.86 dB** |
| Planarità 40 Hz – 5 kHz | — | **0.036 dB** |
| Rotazione di fase a 31 Hz | 4.9° | **4.0°** |
| H2 a 0.3 Vpk | 0.35 % | **0.25 %** |

Il guadagno è stato misurato per due strade indipendenti — rapporto di tensioni
col multimetro e confronto degli sweep in REW — che concordano entro cinque
centesimi di decibel.

Con IDSS che varia di 2.52:1 fra l'esemplare più debole e il più forte, il
guadagno varia di **0.067 dB**, contro gli 0.068 previsti prima di montare il
circuito.

La misura ha anche localizzato un confine che la simulazione non mostrava: la
legge $H_2 \propto A$ è verificata entro il 2 % fino a 0.3 Vpk, ma si rompe a
1 Vpk, dove il margine istantaneo di saturazione scende sotto il mezzo volt —
molto prima del clipping dichiarato a 1.96 Vpk.

Condizioni di misura, analisi degli scarti e foto del banco:
[`VALIDAZIONE_hardware.md`](01_Preamplificatore/VALIDAZIONE_hardware.md)

---

## Blocco 2 — volume e buffer

Potenziometro da 100 kΩ seguito da un inseguitore di tensione, fra lo stadio d'ingresso e l'equalizzatore.

Il buffer non è un lusso. Il blocco 1 esce con 6.8 kΩ d'impedenza, e un potenziometro caricato dallo stadio successivo non attenua più secondo la propria legge: con un carico da 100 kΩ l'errore vale zero agli estremi della corsa e **2.06 dB a metà**. Il carico non attenua la legge del potenziometro, la deforma — e una progressione scelta per essere uniforme all'orecchio smette di esserlo.

Il fondo del potenziometro torna a VMID anziché a massa. Così il cursore si trova già alla tensione di polarizzazione dell'operazionale, non serve un condensatore di accoppiamento, e sulla pista non scorre corrente continua.

**Il limite scoperto in fase di progetto riguarda l'operazionale.** L'intervallo di modo comune del TL072 si ferma circa 4 V sopra il rail negativo: con alimentazione singola a 9 V e VMID a 4.5 V restano 0.5 V di margine verso il basso, contro i 3.2 Vpk che il blocco 1 può consegnare.

| | limite |
|---|---|
| escursione del blocco 1 dopo il potenziometro | ≈ 3.2 Vpk |
| escursione d'uscita del TL072 | ≈ 3.0 Vpk |
| **modo comune all'ingresso del TL072** | **≈ 0.5 Vpk** |

Il buffer è quindi il collo di bottiglia della catena, con circa 16 dB di svantaggio sullo stadio che lo precede. La via d'uscita preferita è l'alimentazione a 18 V con charge pump, già prevista per superare il vincolo di guadagno del blocco 1: risolve entrambi i problemi con un solo componente.

Il punto di lavoro è verificato sul circuito montato — VMID, cursore e uscita del buffer tutti a metà alimentazione. Le misure in alternata attendono il potenziometro A100K.

Documentazione tecnica: [`02_Volume_Buffer/README.md`](02_Volume_Buffer/README.md)

---

## Riprodurre le simulazioni

Serve [LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html).
Aprire [`01_Preamplificatore/PreampJFET_Clean.asc`](01_Preamplificatore/PreampJFET_Clean.asc): contiene già tutte le direttive.

| direttiva | cosa mostra | risultato atteso |
|---|---|---|
| `.op` | punto di lavoro | gate 1.579 V, source 1.521 V, drain 5.866 V |
| `.ac dec 200 1 100k` | risposta in frequenza | piatta a 3.93 dB |
| `.step param k list 1 2 3` | i tre esemplari reali del lotto | curve entro 0.07 dB |
| `.tran` + `.four` | analisi armonica | vedi tabella distorsione |
| `.noise` | rumore | ~17 nV/√Hz all'ingresso |

Le tabelle di validazione e distorsione più sopra sono state prodotte con il modello nominale di catalogo (Vp −0.7 V, BETA 1.224 mA/V²), prima della caratterizzazione. Il file contiene ora i tre esemplari misurati.

**Per l'analisi armonica servono queste opzioni**, altrimenti i risultati sono privi di senso:

```spice
.options plotwinsize=0 numdgt=7
.tran 0 800m 700m 1u
.four 100 9 -1 V(out)
```

`plotwinsize=0` disattiva la compressione dei dati, che altrimenti distrugge l'accuratezza della FFT. La finestra parte a 700 ms perché i condensatori di accoppiamento hanno costanti di tempo di centinaia di millisecondi: prima di allora il circuito non è a regime e la deriva residua si presenta come armoniche spurie.

I risultati di `.four` compaiono in `View → SPICE Error Log` (`Ctrl+L`), non nel grafico.

---

## Caratterizzazione dei componenti

Foglio dati: [`Caratterizzazione_JFET.xlsx`](01_Preamplificatore/Caratterizzazione_JFET.xlsx)

22 esemplari misurati uno per uno: IDSS con il source a massa, poi la corrente di autopolarizzazione su 2.2 kΩ. Due letture per pezzo.

| | misurato | catalogo |
|---|---|---|
| IDSS | 0.242 – 0.610 mA | 0.2 – 1.0 mA |
| Vp | −0.455 – −0.809 V | −0.3 – −1.5 V |
| BETA | 0.919 – 1.174 mA/V² | non specificato |

Il lotto copre il 46 % della gamma di catalogo su IDSS, tutta nella metà bassa. Portando i 22 esemplari nel circuito, il guadagno va da 3.887 a 3.988 dB: **0.101 dB su una dispersione di corrente di 2.5:1**. La simulazione sui limiti di catalogo ne prevedeva 0.089.

### Una correlazione che il datasheet non dichiara

$$I_{DSS} = 0.867 |V_p|^{1.59} \qquad r^2 = 0.997$$

Se la dispersione fosse di sola soglia l'esponente varrebbe 2, perché $I_{DSS} = \beta V_p^2$. Vale 1.59 perché BETA cala quando $|V_p|$ cresce e i due effetti si compensano in parte. È il motivo per cui BETA varia del 6 % mentre IDSS varia del 24 %.

La legge è stata ricavata sui primi quattro esemplari e poi applicata agli altri diciotto, misurati in seguito: scarto medio 1.2 %, massimo 2.5 %.

---

## Stato

- [x] Dimensionamento e progetto
- [x] Validazione in simulazione
- [x] Metodo di caratterizzazione dei componenti
- [x] Saldatura dei JFET su adattatori SOT-23
- [x] Caratterizzazione di 22 esemplari
- [x] Montaggio circuito
- [x] Misure sul circuito montato
- [x] Blocco 2 — progetto e validazione in simulazione
- [x] Blocco 2 — montaggio e punto di lavoro
- [ ] Blocco 2 — misure in alternata (attesa del potenziometro)
- [ ] Blocco 3 — equalizzatore Baxandall a 3 bande
- [ ] Blocco 4 — interfacciamento al DSP

---

## Licenza

MIT — vedi [LICENSE](LICENSE).