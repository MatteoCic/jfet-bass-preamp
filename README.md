# Preamplificatore a JFET per basso elettrico

Un preamp per basso in formato pedale, con uno stadio d'ingresso a J201 progettato per la massima linearità. Sullo stadio d'ingresso calcolo, simulazione e circuito montato concordano entro lo 0.35 %.

<p align="center">
  <img src="01_Preamplificatore/step_spread.png" width="820"><br>
  <em>Risposta in frequenza dello stadio d'ingresso su tre esemplari di J201
  agli estremi della dispersione di catalogo (IDSS 0.2 / 0.6 / 1.0 mA).</em>
</p>

## Cos'è

Il preamp ha un carattere valvolare, un equalizzatore Baxandall a tre bande e un'uscita verso una Daisy Seed. L'architettura è ibrida: la non linearità di tipo valvolare la modella la parte digitale, mentre la catena analogica deve essere il più fedele possibile.

Il motivo è di metodo. Se lo stadio d'ingresso aggiungesse una distorsione sua, non potrei più distinguere il comportamento del modello digitale dai difetti del circuito, e il confronto fra i due, che è l'oggetto del lavoro, non avrebbe più senso. Distorsione, simulazione di cassa ed eventuali effetti arrivano per ultimi, nel DSP.

Il progetto è diviso in blocchi:

| blocco | funzione | cartella |
|---|---|---|
| 1 | stadio d'ingresso a JFET J201, source comune con degenerazione non bypassata | [`01_Preamplificatore`](01_Preamplificatore/README.md) |
| 2 | volume passivo e buffer a operazionale | [`02_Volume_Buffer`](02_Volume_Buffer/README.md) |
| 3 | equalizzatore a 3 bande, guadagno di recupero e uscita verso la Daisy | [`03_Equalizzatore`](03_Equalizzatore/README.md) |

<p align="center">
  <img src="03_Equalizzatore/circuito_completo.jpg" width="500"><br>
  <em>La catena completa (blocchi 1, 2 e 3) montata sulla breadboard, con i quattro potenziometri collegati a filo e la presa di alimentazione.</em>
</p>

Tutta la catena è alimentata a 18 V da un alimentatore esterno. Il blocco 1 è nato a 9 V, e buona parte delle misure qui sotto si riferisce a quella versione.

---

## Blocco 1: stadio d'ingresso

Un pickup passivo non è un generatore ideale: è un'induttanza di 2÷5 H in serie a 5÷15 kΩ che, con la capacità del cavo, risuona fra 2 e 4 kHz. Se la carico con un'impedenza bassa smorzo quella risonanza e cambio il timbro prima ancora che il segnale arrivi agli stadi successivi. Il blocco 1 si occupa solo della trasformazione d'impedenza. Con lo 0.3 % di seconda armonica ai livelli tipici di un basso passivo, il suo contributo resta due ordini di grandezza sotto la distorsione che verrà aggiunta a valle.

### Specifiche (versione a 9 V)

| grandezza | valore |
|---|---|
| Impedenza d'ingresso | 2.2 MΩ |
| Impedenza d'uscita | 6.7 kΩ |
| Guadagno (carico 100 kΩ) | 1.61 × (4.10 dB) |
| Clipping in ingresso | 1.96 Vpk |
| THD (H2) a 300 mVpk | 0.305 % |
| THD (H3) a 300 mVpk | 0.0101 % |
| Rumore riferito all'ingresso | 17.3 nV/√Hz |
| SNR con 300 mVpk | 99 dB |
| Banda | 0.7 Hz – 330 kHz |
| Alimentazione | 9 V, 0.51 mA |

### Schema

<p align="center">
  <img src="01_Preamplificatore/schematico.png" width="820"><br>
  <em>Stadio d'ingresso: common source con J201, polarizzazione a partitore bypassato e degenerazione di source.</em>
</p>

`R_G1`/`R_G2` portano il gate a 1.58 V e `C_BIAS` li cortocircuita in alternata. È quel condensatore che mi permette di avere insieme una polarizzazione stabile e 2.2 MΩ d'impedenza d'ingresso: senza, il segnale vedrebbe gli 82 kΩ del partitore.

`Rs` non è bypassata, ed è la scelta che caratterizza lo stadio. La degenerazione porta il guadagno verso `Rd`/`Rs`, quindi lo fissano due resistenze all'1 % e non il semiconduttore, e riduce la distorsione di $F^2$.

`Rload` non è un componente reale. Rappresenta il potenziometro di volume dello stadio successivo e serve a simulare con il carico giusto; per questo il guadagno è 4.10 dB e non 4.75.

Per la versione a 18 V ho cambiato `R_G2` (47 kΩ), `Rd` (16 kΩ, fatta con 15 kΩ + 1 kΩ) e aggiunto una cella RC che filtra l'alimentazione del solo JFET. Il guadagno sale a circa 11 dB sul potenziometro di volume (12 dB a vuoto) e il clipping in ingresso resta a 1.9 Vpk. I dettagli sono nel README del blocco.

- Documentazione tecnica completa: [`01_Preamplificatore/README.md`](01_Preamplificatore/README.md)
- Distinta componenti: [`COMPONENTI.md`](01_Preamplificatore/COMPONENTI.md)

---

## Da dove viene la distorsione

Il JFET in saturazione segue $I_D = \beta (V_{GS} - V_p)^2$. Se la sviluppo attorno al punto di lavoro, la serie si ferma al secondo ordine, perché la funzione è già un polinomio di secondo grado. Una legge quadratica pura produce quindi una sola armonica, la seconda.

Generalizzando a $i = K x^{n}$, il coefficiente di terzo ordine contiene il fattore $(n-1)(n-2)$, che per $n = 2$ si annulla.

$$\frac{H_2}{H_1} = (n-1) \frac{A}{4X} \qquad \frac{H_3}{H_1} = \frac{(n-1)(n-2)}{24}\left(\frac{A}{X}\right)^{2}$$

Eppure H3 c'è: 0.00995 % a 300 mVpk. E cresce col quadrato dell'ampiezza: 0.00117 / 0.00995 / 0.1214 per 0.1, 0.3 e 1.0 V, cioè ×8.5 e ×12.2 contro ×9 e ×11.1 previsti. Non è rumore, è un meccanismo reale che il modello ideale non descrive.

I contributi sono due, ed entrambi mancano nella quadratica pura.

Il primo è l'anello chiuso da `Rs` non bypassata. La seconda armonica che si sviluppa ai suoi capi torna sul $V_{GS}$ e si mescola con la fondamentale, e il prodotto di una componente a $\omega$ con una a $2\omega$ genera $3\omega$. La retroazione attorno a una non linearità di secondo ordine crea prodotti di terzo ordine che nel dispositivo nudo non c'erano.

Il secondo è `LAMBDA`, la modulazione di canale:

$$I_D = \beta (V_{GS}-V_p)^2 (1 + \lambda V_{DS})$$

Siccome $v_{ds} \approx -A_v v_{gs}$, quel prodotto contiene un termine cubico:

$$I_D \propto v_{gs}^2 (1 - \lambda A_v v_{gs}) = v_{gs}^2 - \lambda A_v v_{gs}^3$$

Il termine in $v_{gs}^3$ è proporzionale al guadagno, quindi cresce quando lo stadio amplifica di più.

Per controprova ho bypassato `Rs` con 100 µF, togliendo l'anello. La previsione era guadagno $\times F = 6.12$ e seconda armonica $\times F^2 = 38$:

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

## Risultati del blocco 1

### Validazione del modello

Ogni grandezza l'ho prima calcolata a mano e poi verificata in LTspice.

| grandezza | calcolo | LTspice | scarto |
|---|---|---|---|
| V(gate) | 1.579 V | 1.57896 V | 0.003 % |
| V(source) | 1.641 V | 1.64369 V | 0.16 % |
| V(drain) | 5.618 V | 5.61301 V | 0.09 % |
| Corrente di riposo | 0.497 mA | 0.498087 mA | 0.2 % |
| Guadagno | 4.10 dB | 4.10 dB | — |

### Distorsione

In simulazione H2 cresce linearmente con l'ampiezza e H3 col quadrato. Il confronto con la misura sul circuito montato è più avanti.

| ampiezza | H2 misurata | H2 prevista | H3 misurata | H3 prevista |
|---|---|---|---|---|
| 0.1 V | 0.1000 % | 0.102 % | 0.00117 % | 0.0011 % |
| 0.3 V | 0.3016 % | 0.305 % | 0.00995 % | 0.0101 % |
| 1.0 V | 1.067 % | 1.018 % | 0.1214 % | 0.1237 % |

Formula di progetto: $H_2/H_1 = A / (4 V_{ov} F^2)$ con $F = 1 + g_m R_s$

Qui contano gli esponenti più dei valori assoluti: triplicando l'ampiezza H2 triplica e H3 cresce di nove volte. Le leggi di scala dello sviluppo in serie si ritrovano in simulazione entro il 7 %.

### Insensibilità alla dispersione del componente

Il J201 ha una dispersione di catalogo di 5:1 su IDSS, e il circuito la assorbe:

| IDSS | Vp | Id | V(drain) | guadagno |
|---|---|---|---|---|
| 0.20 mA | −0.40 V | 0.423 mA | 6.12 V | 4.64 dB |
| 0.60 mA | −0.70 V | 0.497 mA | 5.62 V | 4.74 dB |
| 1.00 mA | −1.00 V | 0.556 mA | 5.22 V | 4.67 dB |

Il merito è della degenerazione di source: con $g_m R_s \gg 1$ il guadagno tende a `Rd`/`Rs`, cioè lo fissano due resistenze all'1 %. Non servono trimmer di taratura né selezione dei componenti.

<p align="center">
  <img src="01_Preamplificatore/step_dettaglio.png" width="820"><br>
  <em>Dettaglio della banda passante, scala verticale espansa a 0.2 dB di fondo scala.
  Guadagno 4.024 / 4.037 / 4.113 dB, dispersione totale 0.089 dB.</em>
</p>

### Verifica sul circuito montato

Ho montato e misurato uno per uno tre esemplari, ai due estremi e al centro del lotto.

| grandezza | previsto | misurato |
|---|---|---|
| Punto di lavoro, 3 esemplari | — | entro **0.34 %** |
| Guadagno, pezzo 6 | 3.86 dB | **3.81 – 3.86 dB** |
| Planarità 40 Hz – 5 kHz | — | **0.036 dB** |
| Rotazione di fase a 31 Hz | 4.9° | **4.0°** |
| H2 a 0.3 Vpk | 0.35 % | **0.25 %** |

Il guadagno l'ho misurato in due modi indipendenti, con il rapporto di tensioni al multimetro e confrontando gli sweep in REW, e i due risultati concordano entro cinque centesimi di decibel.

Con IDSS che varia di 2.52:1 fra l'esemplare più debole e il più forte, il guadagno varia di 0.067 dB, contro gli 0.068 previsti prima di montare il circuito.

La misura ha anche trovato un confine che la simulazione non mostrava. La legge $H_2 \propto A$ vale entro il 2 % fino a 0.3 Vpk, ma si rompe a 1 Vpk, dove il margine istantaneo di saturazione scende sotto il mezzo volt: molto prima del clipping dichiarato a 1.96 Vpk.

Condizioni di misura, analisi degli scarti e foto del banco sono in [`VALIDAZIONE_hardware.md`](01_Preamplificatore/VALIDAZIONE_hardware.md).

---

## Blocco 2: volume e buffer

Un potenziometro da 100 kΩ seguito da un inseguitore di tensione, fra lo stadio d'ingresso e l'equalizzatore.

Il buffer serve perché il blocco 1 esce con 6.8 kΩ d'impedenza (16 kΩ a 18 V), e un potenziometro caricato dallo stadio dopo non attenua più secondo la sua legge. Con un carico da 100 kΩ l'errore è zero agli estremi della corsa e 2.06 dB a metà: il carico deforma la legge, e una progressione scelta per suonare uniforme all'orecchio smette di esserlo.

Il fondo del potenziometro va a VMID e non a massa. Così il cursore è già alla tensione di polarizzazione dell'operazionale, non serve un condensatore di accoppiamento e sulla pista non scorre corrente continua.

In fase di progetto è venuto fuori un limite dell'operazionale. Il modo comune del TL072 si ferma circa 4 V sopra il rail negativo: a 9 V, con VMID a 4.5 V, restano 0.5 V di margine verso il basso contro i 3.2 Vpk che il blocco 1 può consegnare.

| | limite a 9 V |
|---|---|
| escursione del blocco 1 dopo il potenziometro | ≈ 3.2 Vpk |
| escursione d'uscita del TL072 | ≈ 3.0 Vpk |
| **modo comune all'ingresso del TL072** | **≈ 0.5 Vpk** |

A 9 V il buffer era quindi il collo di bottiglia della catena, con circa 16 dB di svantaggio sullo stadio prima. L'ho risolto insieme al vincolo di guadagno del blocco 1 passando a un'alimentazione esterna a 18 V: VMID sale a circa 9 V e il margine verso il basso diventa 5 V. Sulla breadboard a 18 V VMID e l'uscita del buffer stanno a circa 8.9 V.

Documentazione tecnica: [`02_Volume_Buffer/README.md`](02_Volume_Buffer/README.md)

---

## Blocco 3: equalizzatore e uscita

Un Baxandall a tre bande, uno stadio di guadagno di recupero e un partitore che porta il segnale al livello della Daisy Seed. Bassi e alti sono un Baxandall invertente classico; i medi invece richiedono una topologia differenziale, perché la loro induttanza è simulata da un giratore riferito a massa, e in configurazione invertente la rete non avrebbe alcun effetto. In entrambi i casi la risposta con i comandi al centro è piatta per simmetria, senza taratura.

Misure sulla breadboard:

| banda | tipo | frequenza | campo misurato |
|---|---|---|---|
| Bassi | shelving | 100 Hz | ±11.7 dB |
| Medi | campana | ~510 Hz | +12.3 / −12.5 dB |
| Alti | shelving | 3 kHz | ±11 dB |

<p align="center">
  <img src="03_Equalizzatore/misure_rew/04_eq_medi.png" width="700"><br>
  <em>Catena completa misurata in REW: comando dei medi al massimo, al centro e al minimo.</em>
</p>

Sulla catena completa la distorsione a 100 Hz è quasi tutta seconda armonica e va da 0.029 % con il generatore a −20 dBFS a 0.27 % a 0 dBFS. Le curve delle altre bande e le misure di distorsione sono nel README del blocco 3.

Con volume al massimo ed EQ al centro il guadagno atteso è circa +17 dB fino all'uscita dello stadio di recupero e circa +2.9 dB fino all'ingresso della Daisy (30 kΩ). La Daisy va a fondo scala (3.6 Vpp) con circa 1.3 Vpk in ingresso.

Documentazione tecnica: [`03_Equalizzatore/README.md`](03_Equalizzatore/README.md)

---

## Riprodurre le simulazioni

Serve [LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html). Lo stadio d'ingresso è in [`01_Preamplificatore/PreampJFET_Clean.asc`](01_Preamplificatore/PreampJFET_Clean.asc), che contiene già tutte le direttive.

| direttiva | cosa mostra | risultato atteso |
|---|---|---|
| `.op` | punto di lavoro | gate 1.579 V, source 1.521 V, drain 5.866 V |
| `.ac dec 200 1 100k` | risposta in frequenza | piatta a 3.93 dB |
| `.step param k list 1 2 3` | i tre esemplari reali del lotto | curve entro 0.07 dB |
| `.tran` + `.four` | analisi armonica | vedi tabella distorsione |
| `.noise` | rumore | ~17 nV/√Hz all'ingresso |

Le tabelle di validazione e distorsione più sopra le ho prodotte con il modello nominale di catalogo (Vp −0.7 V, BETA 1.224 mA/V²), prima della caratterizzazione. Il file ora contiene i tre esemplari misurati.

Per l'analisi armonica servono queste opzioni, altrimenti i risultati non hanno senso:

```spice
.options plotwinsize=0 numdgt=7
.tran 0 800m 700m 1u
.four 100 9 5 V(out)
```

`plotwinsize=0` disattiva la compressione dei dati, che altrimenti rovina l'accuratezza della FFT. La finestra parte a 700 ms perché i condensatori di accoppiamento hanno costanti di tempo di centinaia di millisecondi: prima il circuito non è a regime, e la deriva residua compare come armoniche spurie. Il terzo argomento di `.four` (`N-Period`) va lasciato a 5.

I risultati di `.four` compaiono in `View → SPICE Error Log` (`Ctrl+L`), non nel grafico.

Le simulazioni del blocco 3 e della catena completa sono descritte nel README del blocco 3.

---

## Caratterizzazione dei componenti

Foglio dati: [`Caratterizzazione_JFET.xlsx`](01_Preamplificatore/Caratterizzazione_JFET.xlsx)

Ho misurato 22 esemplari uno per uno: prima IDSS con il source a massa, poi la corrente di autopolarizzazione su 2.2 kΩ, con due letture per pezzo.

| | misurato | catalogo |
|---|---|---|
| IDSS | 0.242 – 0.610 mA | 0.2 – 1.0 mA |
| Vp | −0.455 – −0.809 V | −0.3 – −1.5 V |
| BETA | 0.919 – 1.174 mA/V² | non specificato |

Il lotto copre il 46 % della gamma di catalogo su IDSS, tutto nella metà bassa. Portando i 22 esemplari nel circuito il guadagno va da 3.887 a 3.988 dB, cioè 0.101 dB su una dispersione di corrente di 2.5:1. La simulazione sui limiti di catalogo ne prevedeva 0.089.

### Una correlazione che il datasheet non dichiara

$$I_{DSS} = 0.867 |V_p|^{1.59} \qquad r^2 = 0.997$$

Se la dispersione fosse solo di soglia l'esponente varrebbe 2, perché $I_{DSS} = \beta V_p^2$. Vale 1.59 perché BETA cala quando $|V_p|$ cresce e i due effetti si compensano in parte. Per questo BETA varia del 6 % mentre IDSS varia del 24 %.

Ho ricavato la legge sui primi quattro esemplari e poi l'ho applicata agli altri diciotto, misurati dopo: scarto medio 1.2 %, massimo 2.5 %.

---

## Stato

- [x] Blocco 1: progetto, simulazione, caratterizzazione di 22 J201, montaggio e misure a 9 V
- [x] Blocco 1: modifica a 18 V e punto di lavoro misurato
- [x] Blocco 2: progetto, simulazione, montaggio e punto di lavoro a 9 V e 18 V
- [x] Blocco 3: progetto, simulazione, montaggio su breadboard e misura dell'equalizzatore
- [ ] Layout e montaggio di tutta la catena su millefori, con collaudo a blocchi
- [ ] Uscita verso la Daisy Seed: collaudo
- [ ] Parte digitale (Daisy Seed)

---

## Licenza

MIT, vedi [LICENSE](LICENSE).
