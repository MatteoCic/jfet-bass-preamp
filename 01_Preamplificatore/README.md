# Blocco 1 — Dimensionamento

## Vincoli

| | |
|---|---|
| Alimentazione | 9 V (pila) |
| Impedenza d'ingresso | ≥ 1 MΩ, per non smorzare la risonanza del pickup |
| Ingresso massimo senza clipping | 1.9 Vpk (basso attivo, pennata forte) |
| Distorsione | trascurabile rispetto a quella che il DSP introdurrà a valle |
| Consumo | compatibile con l'alimentazione a pila |

---

## Il compromesso che decide tutto

Con clipping simmetrico su 9 V l'escursione disponibile al drain è circa 3.4 Vpk. Il prodotto fra guadagno e ampiezza massima d'ingresso è quindi fissato:

$$A_v \times A_{in,max} \approx 3.4\ \text{V}$$

Non è un limite della topologia ma del bilancio di tensione. La scansione sullo spazio di progetto — tensione di polarizzazione del gate $V_g$ contro $R_s$ — lo conferma:

| $V_g$ | $R_s$ | $A_v$ | clipping in ingresso | H2 a 1 Vpk |
|---|---|---|---|---|
| 0 V (autopolarizzazione pura) | 3.3 kΩ | 17.6 dB | 0.55 Vpk | 6.3 % |
| 0.8 V | 3.3 kΩ | 9.5 dB | 1.26 Vpk | 1.9 % |
| **1.58 V** | **3.3 kΩ** | **4.7 dB** | **1.93 Vpk** | **1.0 %** |
| 2.2 V | 3.3 kΩ | 1.6 dB | 2.54 Vpk | 0.7 % |

Il vincolo sull'ingresso massimo seleziona la terza riga. Il guadagno che ne risulta è basso, ma è la conseguenza corretta della specifica: l'amplificazione va collocata a valle, in uno stadio a operazionale dove l'impedenza è bassa e l'headroom costa poco.

---

## Scelte di topologia

**Polarizzazione a partitore anziché autopolarizzazione pura.** Con il gate a massa, corrente e $R_s$ restano vincolate fra loro e non è possibile ottenere insieme corrente sufficiente e degenerazione forte. Portando il gate a 1.58 V le due grandezze si separano.

**`Rs` non bypassata.** È la scelta che caratterizza lo stadio. Con $F = 1 + g_m R_s = 6.15$, il guadagno tende a $R_d/R_s$ — fissato da due resistenze all'1 % anziché dal semiconduttore — e la distorsione si riduce di $F^2$. Il prezzo è il guadagno, che scende da circa 20 dB a 4.1.

**Partitore bypassato.** `C_BIAS` cortocircuita `R_G1`/`R_G2` in alternata. Senza, l'impedenza d'ingresso crollerebbe agli 82 kΩ del partitore; con il bypass la definisce la sola `R_G`.

---

## Dimensionamento

Punto di lavoro con l'esemplare tipico (IDSS 0.6 mA, $V_p$ = −0.7 V):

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

I poli passa-alto sono collocati almeno una decade sotto i 31 Hz del Si basso non per l'attenuazione — trascurabile — ma per la rotazione di fase: tre poli a 34 Hz produrrebbero 143° a 31 Hz, sufficienti a degradare il transiente d'attacco.

---

## Dispersione del componente

Il J201 ha IDSS fra 0.2 e 1.0 mA e $V_p$ fra −0.4 e −1.0 V, un rapporto di 5:1. La degenerazione la assorbe:

| IDSS | $V_p$ | $I_d$ | $V_d$ | $A_v$ |
|---|---|---|---|---|
| 0.20 mA | −0.40 V | 0.423 mA | 6.12 V | 4.64 dB |
| 0.60 mA | −0.70 V | 0.497 mA | 5.62 V | 4.74 dB |
| 1.00 mA | −1.00 V | 0.556 mA | 5.22 V | 4.67 dB |

Con polarizzazione fissa, gli stessi tre esemplari darebbero correnti da 0.028 a 0.563 mA: il primo interdetto, il terzo saturo. Il circuito non richiede trimmer né selezione dei componenti.

Una Monte Carlo su 20 000 campioni con resistenze al 5 % lascia $V_d$ fra 5.08 e 6.08 V e il guadagno fra 3.30 e 4.90 dB. La tolleranza all'1 % è necessaria solo su `R_G1` e `R_G2`.

---

## Sviluppo a 18 V

Il vincolo $A_v \times A_{in,max}$ si supera solo alzando l'alimentazione. Con un charge pump (ICL7660 o TC1044S in configurazione raddoppiatore) e la stessa topologia:

| | 9 V | 18 V |
|---|---|---|
| `Rd` | 6.8 kΩ | 16.4 kΩ |
| $V_d$ | 5.6 V | 10.1 V |
| Guadagno | 4.1 dB | **12.4 dB** |
| Clipping | 1.9 Vpk | 1.9 Vpk |

Il punto di clipping resta invariato mentre il guadagno triplica. È la soluzione adottata dai preamplificatori per basso commerciali.
