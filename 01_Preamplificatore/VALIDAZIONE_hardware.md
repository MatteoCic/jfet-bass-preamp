# Validazione su hardware

Confronto fra il punto di lavoro previsto e quello misurato sul circuito montato,
su tre esemplari scelti agli estremi e al centro del lotto caratterizzato.

---

## Condizioni

<p align="center">
  <img src="banco_misura.jpg" width="820"><br>
  <em>Lo stadio montato su breadboard. Il JFET, al centro, è montato su
  adattatore SOT-23 e si sostituisce senza dissaldare nulla.</em>
</p>

| | |
|---|---|
| Strumento | Fluke 75, 3200 punti, 0.5 % di base in continua |
| Alimentazione | pila alcalina 9 V, misurata **8.74 V** a vuoto e sotto carico |
| Montaggio | breadboard, JFET su adattatore SOT-23 → 2.54 mm |
| Ingresso | cortocircuitato a massa |
| Temperatura | ambiente, ~24 °C |

Resistenze misurate una per una, con un reoforo sollevato dalla basetta:

| rif. | nominale | misurata |
|---|---|---|
| `R_G1` | 470 kΩ | 472 kΩ |
| `R_G2` | 100 kΩ | 101.2 kΩ |
| `Rd` | 6.8 kΩ | 6.73 kΩ |
| `Rs` | 3.3 kΩ | 3252 Ω |

Da queste, la tensione di polarizzazione del gate vale **1.5431 V**.
Il multimetro ne legge 1.5320: i suoi 10 MΩ caricano il partitore mentre lo si osserva.
Per questo la previsione usa 1.5431 e non il valore letto.

---

## Gli esemplari

Scelti dalla caratterizzazione del lotto: i due estremi e il mediano.

| pezzo | IDSS | $V_p$ | $\beta$ |
|---|---|---|---|
| **10** | 0.2418 mA | −0.4547 V | 1.1698 mA/V² |
| **21** | 0.3837 mA | −0.6048 V | 1.0490 mA/V² |
| **6** | 0.6102 mA | −0.8090 V | 0.9324 mA/V² |

Fra il primo e l'ultimo, IDSS varia di **2.52 : 1**.

<p align="center">
  <img src="adattatore.jpg" width="420"><br>
  <em>MMBFJ201 in SOT-23 saldato su adattatore a passo 2.54 mm. La marcatura
  <code>62P</code> sul dorso identifica il J201; la sigla del J202 sarebbe 62Q.</em>
</p>

---

## Previsione contro misura

| pezzo | grandezza | previsto | misurato | scarto |
|---|---|---|---|---|
| **10** | V(source) | 1.3927 V | 1.3880 V | −0.34 % |
| | V(drain) | 5.8578 V | 5.8500 V | −0.13 % |
| | V(Rd) | 2.8822 V | 2.8770 V | −0.18 % |
| **21** | V(source) | 1.4875 V | 1.4830 V | −0.30 % |
| | V(drain) | 5.6616 V | 5.6500 V | −0.20 % |
| | V(Rd) | 3.0784 V | 3.0750 V | −0.11 % |
| **6** | V(source) | 1.6209 V | 1.6190 V | −0.12 % |
| | V(drain) | 5.3855 V | 5.3700 V | −0.29 % |
| | V(Rd) | 3.3545 V | 3.3400 V | −0.43 % |

La corrente di riposo si ricava per due strade indipendenti, che devono dare lo stesso numero:

$$I_d = \frac{V_S}{R_S} \qquad I_d = \frac{V(R_d)}{R_d}$$

| pezzo | da `Rs` | da `Rd` | scarto |
|---|---|---|---|
| 10 | 0.4268 mA | 0.4275 mA | 0.16 % |
| 21 | 0.4560 mA | 0.4569 mA | 0.19 % |
| 6 | 0.4978 mA | 0.4963 mA | 0.31 % |

Il pezzo 6 concorda peggio degli altri due per un motivo strumentale, non fisico.
La sua caduta su `Rd` vale 3.34 V e supera di poco il fondo scala dei 3.2 V,
quindi il multimetro passa alla portata dei 32 V e la risoluzione scende da 1 a 10 mV.
Sugli altri due la lettura resta sotto i 3.2 V.

---

## Il risultato

| | pezzo 10 | pezzo 21 | pezzo 6 |
|---|---|---|---|
| IDSS | 0.2418 mA | 0.3837 mA | 0.6102 mA |
| V(source) | 1.3880 V | 1.4830 V | 1.6190 V |
| V(drain) | 5.8500 V | 5.6500 V | 5.3700 V |
| $V_{GS}$ | +0.1551 V | +0.0601 V | −0.0759 V |
| $I_d$ | 0.4268 mA | 0.4560 mA | 0.4978 mA |
| $g_m$ | 1.4132 mS | 1.3833 mS | 1.3626 mS |
| $F = 1 + g_m R_s$ | 5.596 | 5.498 | 5.431 |
| **Guadagno** | **3.9833 dB** | **3.9458 dB** | **3.9162 dB** |

**IDSS varia di 2.52 : 1. Il guadagno varia di 0.067 dB.**

<p align="center">
  <img src="source_pezzo6.jpg" width="384">
  <img src="source_pezzo10.jpg" width="350"><br>
  <em>Tensione di source sui due esemplari agli estremi del lotto: 1.620 V sul
  pezzo 6, 1.388 V sul pezzo 10. Fra le due misure il guadagno cambia di
  0.067 dB.</em>
</p>

Il punto di lavoro invece si muove eccome: 231 mV sul source, 480 mV sul drain.
Non è che il circuito ignori la dispersione — la assorbe.

Il meccanismo si legge nelle due righe centrali. L'esemplare più debole ha meno
corrente ma $\beta$ più alto, e il risultato netto è che $g_m$ **sale** del 3.7 %.
Nello stesso passaggio $F$ sale del 3.0 %. Siccome

$$A_v = \frac{g_m R_{ac}}{F}$$

i due movimenti si elidono quasi del tutto e resta lo 0.7 %.

La simulazione sui limiti di catalogo prevedeva 0.089 dB, quella sui tre
esemplari reali 0.068 dB. Misurato: 0.067 dB.

---

## Guadagno misurato

Misurato direttamente sul pezzo 6, come rapporto fra due tensioni lette con lo
stesso strumento sulla stessa scala: sinusoide a 100 Hz generata dall'interfaccia
audio, multimetro in alternata prima all'ingresso e poi all'uscita del circuito.

| | |
|---|---|
| $V_{in}$ | 216 mV |
| $V_{out}$ | 335 mV |
| **Guadagno** | **3.812 dB** |

Il confronto con la previsione richiede di considerare tutto ciò che carica
l'uscita, non solo `Rload`:

| carico effettivo | previsto |
|---|---|
| solo `Rload` 100 kΩ | 3.916 dB |
| + ingresso strumento dell'interfaccia, 1 MΩ | 3.862 dB |
| + puntale del multimetro, 10 MΩ | **3.857 dB** |

| | |
|---|---|
| Previsto | 3.857 dB |
| Misurato | **3.812 dB** |
| Scarto | −0.045 dB |
| Incertezza da risoluzione | ±0.048 dB |

Lo scarto è più piccolo dell'incertezza. Con un millivolt di risoluzione su
entrambe le letture non si risolve meglio di cinque centesimi di decibel: per un
accordo esatto sarebbero serviti 336.7 mV in uscita, contro i 335 letti.

Un rapporto fra tensioni misurate con lo stesso strumento è insensibile al suo
errore di guadagno, che si semplifica nella divisione — la stessa proprietà
sfruttata per il rapporto del partitore di polarizzazione.

---

## Risposta in frequenza

Sweep logaritmico da 5 Hz a 24 kHz generato dall'interfaccia audio, acquisito con
REW. La risposta della scheda è stata rilevata separatamente in anello chiuso e
sottratta come calibrazione: quello che segue è il circuito.

| banda | escursione |
|---|---|
| 40 Hz – 5 kHz | **0.036 dB** |
| 31 Hz – 10 kHz | 0.110 dB |
| 20 Hz – 20 kHz | 0.377 dB |

La caduta a 20 kHz è il residuo della scheda dopo la correzione, non un limite
dello stadio. In basso la risposta non raggiunge i −0.5 dB nemmeno a 5 Hz.

### La rotazione di fase

La fase misurata vale −180°: lo stadio inverte, come previsto per un common
source. Quello che conta è lo **scarto** da 180°, cioè la rotazione introdotta
dai poli passa-alto.

| frequenza | rotazione |
|---|---|
| 100 Hz | 1.14° |
| 41 Hz | 3.01° |
| **31 Hz** | **4.01°** |
| 20 Hz | 6.26° |

I poli sono stati collocati sotto i 2 Hz non per l'attenuazione, che a 31 Hz è
già trascurabile, ma proprio per contenere questa rotazione. Il confronto con
l'alternativa scartata quantifica la scelta:

| a 31 Hz, il Si più basso del basso | rotazione |
|---|---|
| Tre poli a 34 Hz | 143° |
| **Questo circuito, misurato** | **4.01°** |

### Limiti della misura

L'interfaccia ha i propri punti a −3 dB a 5.9 Hz e 22.4 kHz, con 1.2 dB di
planarità in banda audio. La calibrazione li corregge, ma la correzione non è
esatta dove il filtro della scheda è ripido.

L'effetto si legge nel confronto con la previsione: 4.01° misurati contro 4.91°
calcolati a 31 Hz, e −0.49 dB contro −0.60 a 5 Hz. Entrambi inferiori al
previsto e nella stessa proporzione, come ci si attende da una correzione che
sovrastima il filtro della scheda.

I poli dichiarati a 0.72 e 1.6 Hz restano quindi risultati di simulazione: stanno
un ordine di grandezza sotto ciò che questa catena di misura può risolvere.

---

## Distorsione

Sinusoide a 100 Hz — la stessa frequenza della simulazione — analizzata con
l'RTA di REW: FFT da 64k, finestra di Hann, 16 medie.

Il residuo dello strumento è stato misurato per primo, in anello chiuso e allo
stesso livello:

| | scheda sola |
|---|---|
| 2ª armonica | 0.0016 % |
| 3ª armonica | 0.00030 % |

Due ordini di grandezza sotto il segnale da misurare: trascurabile.

### I tre punti

| ampiezza | H2 | H3 | livello all'ADC |
|---|---|---|---|
| 0.100 Vpk | 0.080 % | 0.0025 % | −22 dBFS |
| 0.305 Vpk | 0.25 % | 0.017 % | −12.3 dBFS |
| 0.997 Vpk | 0.60 % | 0.34 % | −9.8 dBFS |

### Le leggi di scala

Lo sviluppo in serie prevede H2 lineare nell'ampiezza e H3 quadratica.

| intervallo | esponente H2 | esponente H3 |
|---|---|---|
| 0.100 → 0.305 Vpk | **1.024** | 1.723 |
| 0.305 → 0.997 Vpk | 0.740 | 2.533 |

Nel primo tratto la seconda armonica è lineare **entro il 2 %**: la formula di
progetto $H_2/H_1 = A/(4 V_{ov} F^2)$ risulta verificata sperimentalmente.

Nel secondo tratto la relazione si rompe: H2 comprime, H3 accelera.

### Dove finisce la validità del modello

La rottura ha una causa precisa, che si vede calcolando il **margine di
saturazione istantaneo** — quanto resta fra $V_{DS}$ e $V_{ov}$ nel punto
peggiore della sinusoide, con il drain al minimo e il source al massimo:

| ampiezza | margine |
|---|---|
| 0.100 Vpk | +2.763 V |
| 0.305 Vpk | +2.239 V |
| **0.997 Vpk** | **+0.469 V** |

A un volt di picco il margine scende sotto il mezzo volt. Il JFET è ancora in
saturazione e non tosa, ma lavora appena sopra il confine, dove la legge
quadratica pura non lo descrive più. Ne conseguono i termini di ordine superiore
visibili nello spettro e la compressione della seconda armonica.

Il confronto con l'esemplare usato in simulazione spiega perché lì il fenomeno
non emergeva:

| | margine a 1.0 Vpk |
|---|---|
| Esemplare nominale, 9.00 V | +0.736 V |
| Pezzo 6, 8.74 V | +0.461 V |

Il pezzo 6 ha $V_{ov}$ più alta e drain più basso, e la pila era scarica di un
quarto di volt: il margine si riduce del 37 %.

### Conseguenza di progetto

Il clipping dichiarato a 1.96 Vpk è corretto: è dove il segnale viene tosato. Ma
la legge di progetto smette di valere **già a metà di quel valore**. Fra 1 e
2 Vpk lo stadio non tosa e non è più il dispositivo quadratico che il modello
descrive.

Non è un limite operativo: un basso passivo produce due o trecento millivolt,
dove il margine supera i due volt e la legge regge. È però un confine di validità
che la simulazione non aveva messo in evidenza, e che la misura ha localizzato.

---

## Misurato e dedotto

Sono dati sperimentali il **punto di lavoro**, che sono tensioni lette ai capi di
componenti noti, e il **guadagno**, che è un rapporto fra tensioni misurate.

Restano grandezze derivate $g_m$ e $F$, calcolate dal punto di lavoro attraverso
il modello a piccolo segnale.

Resta non verificato $\lambda$, la modulazione di canale: vale 2.5 mS per
assunzione del modello SPICE e non è stato misurato su questi esemplari.

Sono misurate anche **planarità e rotazione di fase** in banda audio, entro i
limiti della catena di misura descritti sopra, e la **distorsione armonica** ai
tre livelli riportati.

Resta non verificato $\lambda$, e con esso l'esatta ripartizione fra i due
meccanismi che generano la terza armonica.

---

## I residui

Quindici confronti fra previsione e misura, su tre esemplari.

| | |
|---|---|
| Scarto medio | **−0.24 %** |
| Deviazione standard | 0.12 % |
| Scarti negativi | **15 su 15** |

Tutti dello stesso segno: è un effetto sistematico, non dispersione casuale.
I candidati sono l'errore di guadagno del multimetro, l'incertezza sulle
resistenze del partitore, e la deriva termica fra la caratterizzazione dei
componenti e questa sessione.

Non è possibile attribuirlo con questa strumentazione: 0.24 % sta dentro lo
0.5 % di accuratezza dichiarata del Fluke. Servirebbe un riferimento di tensione
tarato per distinguere le tre ipotesi.

### Il residuo sul guadagno è un'altra cosa

Anche la misura del guadagno cade sotto la previsione, dello 0.5 % in lineare.
Sarebbe comodo attribuirla alla stessa causa, ma non regge: il guadagno è un
**rapporto** fra due tensioni, e in un rapporto l'errore di guadagno dello
strumento si semplifica. Qualunque cosa spieghi i residui in continua, non
spiega questo.

Nella catena che porta al guadagno previsto c'è un solo parametro che non è
stato misurato: $\lambda$, la modulazione di canale, presa a 2.5 mS dal modello
SPICE. Entra attraverso $r_o = 1/(\lambda I_d)$, e quindi nella resistenza di
carico vista dal drain.

Rifacendo il conto a ritroso, il valore che riproduce esattamente la misura è
**4.1 mS**. È un'ipotesi coerente e verificabile: basterebbe misurare la
pendenza di $I_D$ contro $V_{DS}$ in saturazione su questi stessi esemplari.

---

## Nota sulla $V_{GS}$ positiva

Sui due esemplari a soglia più bassa la tensione gate-source di riposo risulta
**positiva**, fino a +0.155 V sul pezzo 10. È insolito per un JFET, che di norma
lavora con il gate negativo rispetto al source.

Non compromette il funzionamento. A quella tensione la giunzione di gate conduce
qualche picoampere, e la caduta sui 2.2 MΩ di `R_G` resta sotto il millivolt.
Estrapolando al limite di catalogo — $V_p$ = −0.3 V — la $V_{GS}$ arriverebbe a
+0.23 V, la corrente di gate a 0.28 nA e l'errore sulla polarizzazione a 0.04 %.
