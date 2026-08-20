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

## Misurato e dedotto

Il punto di lavoro è misurato: sono tensioni lette ai capi di componenti noti.

Il guadagno **non lo è**. È ricavato dal punto di lavoro applicando il modello a
piccolo segnale, con $\lambda$ = 2.5 mS assunto dal modello SPICE e non verificato
su questi esemplari. Una misura diretta richiede un generatore di segnale ed è
il passo successivo.

Anche $g_m$ e $F$ sono grandezze derivate, non lette.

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

---

## Nota sulla $V_{GS}$ positiva

Sui due esemplari a soglia più bassa la tensione gate-source di riposo risulta
**positiva**, fino a +0.155 V sul pezzo 10. È insolito per un JFET, che di norma
lavora con il gate negativo rispetto al source.

Non compromette il funzionamento. A quella tensione la giunzione di gate conduce
qualche picoampere, e la caduta sui 2.2 MΩ di `R_G` resta sotto il millivolt.
Estrapolando al limite di catalogo — $V_p$ = −0.3 V — la $V_{GS}$ arriverebbe a
+0.23 V, la corrente di gate a 0.28 nA e l'errore sulla polarizzazione a 0.04 %.
