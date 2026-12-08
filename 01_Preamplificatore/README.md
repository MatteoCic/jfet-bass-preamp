# Blocco 1: dimensionamento

## Vincoli

| | |
|---|---|
| Alimentazione | 9 V (pila) |
| Impedenza d'ingresso | ≥ 1 MΩ, per non smorzare la risonanza del pickup |
| Ingresso massimo senza clipping | 1.9 Vpk (basso attivo, pennata forte) |
| Distorsione | trascurabile rispetto a quella che il DSP introdurrà a valle |
| Consumo | compatibile con l'alimentazione a pila |

---

## Guadagno contro headroom

Tutto il dimensionamento parte da qui. Con clipping simmetrico su 9 V al drain restano circa 3.4 Vpk di escursione, e questo fissa il prodotto fra guadagno e ampiezza massima d'ingresso:

$$A_v \times A_{in,max} \approx 3.4\ \text{V}$$

Non dipende dalla topologia, è una questione di bilancio di tensione. Ho fatto una scansione dello spazio di progetto, tensione di polarizzazione del gate $V_g$ contro $R_s$, e i numeri lo confermano:

| $V_g$ | $R_s$ | $A_v$ | clipping in ingresso | H2 a 1 Vpk |
|---|---|---|---|---|
| 0 V (autopolarizzazione pura) | 3.3 kΩ | 17.6 dB | 0.55 Vpk | 6.3 % |
| 0.8 V | 3.3 kΩ | 9.5 dB | 1.26 Vpk | 1.9 % |
| **1.58 V** | **3.3 kΩ** | **4.7 dB** | **1.93 Vpk** | **1.0 %** |
| 2.2 V | 3.3 kΩ | 1.6 dB | 2.54 Vpk | 0.7 % |

Il requisito sull'ingresso massimo porta alla terza riga. Il guadagno è basso, ma è quello che la specifica consente: l'amplificazione la metto più avanti, in uno stadio a operazionale, dove l'impedenza è bassa e l'headroom costa poco.

---

## Scelte di topologia

<p align="center">
  <img src="schematico.png" width="820"><br>
  <em>Stadio d'ingresso: common source con J201, polarizzazione a partitore bypassato e degenerazione di source.</em>
</p>

Ho polarizzato il gate con un partitore invece di metterlo a massa. In autopolarizzazione pura corrente e $R_s$ sono legate fra loro, e non si riesce ad avere insieme abbastanza corrente e una degenerazione forte. Con il gate a 1.58 V le due cose diventano indipendenti.

`Rs` non è bypassata, ed è la scelta che caratterizza lo stadio. Con $F = 1 + g_m R_s = 6.15$ il guadagno tende a $R_d/R_s$, cioè lo decidono due resistenze all'1 % e non il semiconduttore, e la distorsione cala di un fattore $F^2$. In cambio il guadagno scende da circa 20 dB a 4.1.

Il partitore invece è bypassato: `C_BIAS` cortocircuita `R_G1`/`R_G2` in alternata. Senza questo condensatore l'impedenza d'ingresso scenderebbe agli 82 kΩ del partitore, mentre così la fissa soltanto `R_G`.

---

## Dimensionamento

Punto di lavoro calcolato con un esemplare tipico (IDSS 0.6 mA, $V_p$ = −0.7 V):

```
Vbias = 9 · 100k/570k = 1.579 V
Id    = 0.497 mA      Vov = 0.637 V     Vgs = −0.063 V
Vs    = 1.641 V       Vd  = 5.618 V     Vds = 3.976 V
gm    = 1.561 mS      F   = 6.15
```

| componente | valore | criterio |
|---|---|---|
| `R_G1`/`R_G2` | 470 k / 100 k | $V_g$ = 1.58 V; impedenza 82 kΩ, bassa abbastanza da essere silenziosa |
| `R_G` | 2.2 MΩ | definisce da sola la $Z_{in}$, essendo il partitore bypassato |
| `Rs` | 3.3 kΩ | porta $I_d$ a ~0.5 mA e $g_m R_s$ a 5.2 |
| `Rd` | 6.8 kΩ | $V_d$ = 5.6 V, escursione simmetrica: $V_{CC} - V_d = V_d - V_s - V_{ov}$ |
| `Rgs` | 2.2 kΩ | gate stopper; contenuta perché il suo rumore termico (6 nV/√Hz) entra in serie al segnale |
| `Cg` | 220 pF C0G | con `Rgs` taglia a 329 kHz, sotto la banda delle onde medie |
| `Cin` | 100 nF | polo a 0.72 Hz su 2.2 MΩ |
| `Cout` | 1 µF | polo a 1.6 Hz sul carico da 100 kΩ |
| `C_BIAS` | 10 µF | polo a 0.19 Hz sugli 82 kΩ del partitore |

Ho messo tutti i poli passa-alto almeno una decade sotto i 31 Hz del Si basso. L'attenuazione a quelle frequenze sarebbe comunque trascurabile; il problema è la rotazione di fase. Tre poli a 34 Hz darebbero 143° a 31 Hz, abbastanza da rovinare il transiente d'attacco.

---

## Dispersione del componente

Il J201 ha IDSS fra 0.2 e 1.0 mA e $V_p$ fra −0.4 e −1.0 V, quindi un rapporto di 5:1 fra un esemplare e l'altro. La degenerazione lo assorbe quasi tutto:

| IDSS | $V_p$ | $I_d$ | $V_d$ | $A_v$ |
|---|---|---|---|---|
| 0.20 mA | −0.40 V | 0.423 mA | 6.12 V | 4.64 dB |
| 0.60 mA | −0.70 V | 0.497 mA | 5.62 V | 4.74 dB |
| 1.00 mA | −1.00 V | 0.556 mA | 5.22 V | 4.67 dB |

<p align="center">
  <img src="step_spread.png" width="820"><br>
  <em>Risposta in frequenza simulata con i tre esemplari della tabella (IDSS 0.2 / 0.6 / 1.0 mA).</em>
</p>

<p align="center">
  <img src="step_dettaglio.png" width="820"><br>
  <em>Dettaglio della banda passante, scala verticale espansa a 0.2 dB di fondo scala.
  Guadagno 4.024 / 4.037 / 4.113 dB, dispersione totale 0.089 dB.</em>
</p>

Per confronto, con una polarizzazione fissa gli stessi tre esemplari darebbero correnti da 0.028 a 0.563 mA: il primo interdetto, il terzo saturo. Con questo circuito invece non servono trimmer né selezione dei pezzi.

Ho fatto anche una Monte Carlo su 20 000 campioni con resistenze al 5 %: $V_d$ resta fra 5.08 e 6.08 V e il guadagno fra 3.30 e 4.90 dB. L'1 % serve solo su `R_G1` e `R_G2`.

---

## Passaggio a 18 V

Tutto quello che c'è sopra è il progetto a 9 V, quello montato e misurato in [`VALIDAZIONE_hardware.md`](VALIDAZIONE_hardware.md). L'unico modo di superare il vincolo $A_v \times A_{in,max}$ è alzare l'alimentazione, e la versione attuale del preamp va a 18 V.

La prima stima l'avevo fatta pensando a un charge pump (ICL7660 o TC1044S come raddoppiatore), con la stessa topologia:

| | 9 V | 18 V |
|---|---|---|
| `Rd` | 6.8 kΩ | 16.4 kΩ |
| $V_d$ | 5.6 V | 10.1 V |
| Guadagno | 4.1 dB | **12.4 dB** |
| Clipping | 1.9 Vpk | 1.9 Vpk |

Il clipping resta dov'era e il guadagno triplica. È la stessa strada che seguono i preamplificatori per basso commerciali.

Alla fine il charge pump l'ho scartato e uso un alimentatore esterno a 18 V (Donner DP-2, centro negativo) con un 1N5817 in serie per la protezione contro l'inversione: la rotaia sta a circa 17.9 V. Rispetto al progetto a 9 V cambiano tre cose:

| componente | 9 V | 18 V |
|---|---|---|
| `R_G2` | 100 kΩ | 47 kΩ |
| `Rd` | 6.8 kΩ | 16 kΩ (15 kΩ + 1 kΩ in serie) |
| `R_filt` + `C_filt` | non c'era | 1 kΩ + 100 µF/35 V |

`R_G2` va cambiata perché il partitore dà $V_g$ come frazione dell'alimentazione: lasciato a 470 k / 100 k, a 18 V porterebbe il gate a 3.16 V, la corrente raddoppierebbe e il JFET finirebbe in zona triodo.

`R_filt` e `C_filt` fanno una cella RC che alimenta solo `Rd` e `R_G1` (la rotaia `VF`). Lo stadio a JFET ha una reiezione dell'alimentazione modesta, circa −34.8 dB, e con 1 kΩ + 100 µF il ronzio a 100 Hz cala di altri 36 dB. Gli operazionali restano sulla rotaia non filtrata. Il dettaglio dei calcoli è in [`ALIMENTAZIONE_18V.md`](ALIMENTAZIONE_18V.md).

Siccome la polarizzazione è un rapporto, il punto di lavoro si riscala con l'alimentazione: fra 9 e 24 V il guadagno si sposta di 0.66 dB e a cambiare è solo l'headroom.

Punto di lavoro misurato sulla breadboard a 18 V, con il J201 n. 6:

| punto | misurato |
|---|---|
| rotaia dopo il 1N5817 | ≈ 17.9 V |
| `VF` | ≈ 17.3 V |
| gate (sul + di `C_BIAS`) | ≈ 1.58 V |
| source | ≈ 1.65 V |
| drain | ≈ 9.0 V ($I_d$ ≈ 0.51 mA) |

Il gate va misurato sul + di `C_BIAS` e non sul piedino: sul piedino i 2.2 MΩ di `R_G` finiscono in serie ai 10 MΩ del multimetro e la lettura esce più bassa del 18 %.

---

## Altri documenti in questa cartella

| | |
|---|---|
| [`VALIDAZIONE_hardware.md`](VALIDAZIONE_hardware.md) | misure sul circuito montato a 9 V, con le foto del banco e degli adattatori |
| [`ALIMENTAZIONE_18V.md`](ALIMENTAZIONE_18V.md) | calcoli della revisione a 18 V: punto di lavoro, filtro di alimentazione, effetti sui blocchi 2 e 3 |
| [`MODIFICHE_BLOCCO1_18V.md`](MODIFICHE_BLOCCO1_18V.md) | foglio di lavoro per modificare il blocco 1 ai valori per 18 V, con collegamenti e valori attesi |
| [`COMPONENTI.md`](COMPONENTI.md) | distinta componenti |
| [`Caratterizzazione_JFET.xlsx`](Caratterizzazione_JFET.xlsx) | misure dei 22 J201 |
| `PreampJFET_Clean.asc` | simulazione LTspice dello stadio |
