# Revisione a 18 V

Qui raccolgo i calcoli fatti per portare la catena da 9 V a 18 V. All'inizio era un documento di previsione; ora la revisione è montata sulla breadboard, alimentata da un alimentatore esterno a 18 V, e in fondo ci sono i primi valori misurati.

I motivi per passare a 18 V erano due, indipendenti fra loro:

- il vincolo $A_v \times A_{in,max} \approx 3.4$ V del blocco 1, che a 9 V limita il guadagno del primo stadio a 4 dB;
- il modo comune del TL072 nel blocco 2, che si ferma 4 V sopra il rail negativo e con VMID a 4.5 V lascia mezzo volt di margine verso il basso.

Alzare l'alimentazione li risolve tutti e due.

---

## Blocco 1

| componente | 9 V | 18 V |
|---|---|---|
| `R_G2` | 100 kΩ | **47 kΩ** |
| `Rd` | 6.8 kΩ | **16 kΩ** (15 kΩ + 1 kΩ in serie) |
| `R_G`, `Rgs`, `Rs`, `R_G1` | — | invariati |
| `Cin`, `Cg`, `Cout`, `C_BIAS` | — | invariati |

Va cambiata anche `R_G2` perché il partitore dà $V_g$ come frazione dell'alimentazione. Lasciato a 470 k / 100 k, a 18 V porterebbe il gate a 3.16 V invece di 1.58: la corrente raddoppierebbe, il drain scenderebbe a due volt e il JFET finirebbe in zona triodo. Il rapporto del partitore deve passare da 5.7 a circa 11.

### Punto di lavoro e prestazioni previste

| | 9 V | 18 V |
|---|---|---|
| Tensione di gate | 1.579 V | 1.636 V |
| Corrente di riposo | 0.462 mA | 0.477 mA |
| Tensione di source | 1.524 V | 1.574 V |
| Tensione di drain | 5.86 V | 10.37 V |
| Escursione disponibile, su / giù | 3.14 / 3.70 V | 7.63 / 8.13 V |
| Fattore di degenerazione $F$ | 5.62 | 5.65 |
| Guadagno a vuoto | 4.58 dB | 12.04 dB |
| **Guadagno sul potenziometro da 100 kΩ** | **4.01 dB** | **10.75 dB** |
| Clipping in ingresso | 1.85 Vpk | 1.91 Vpk |
| Impedenza d'uscita | 6.8 kΩ | 16 kΩ |

Corrente, degenerazione e clipping restano quasi uguali. Cambia solo il guadagno, e cambia perché c'è più tensione a disposizione, non perché sia cambiata la topologia.

### Insensibilità alla tensione di alimentazione

La polarizzazione è un rapporto, quindi tutto il punto di lavoro si riscala con l'alimentazione:

| rail | corrente | drain | guadagno | clipping in ingresso |
|---|---|---|---|---|
| 24 V | 0.616 mA | 14.15 V | 12.23 dB | 2.41 Vpk |
| 20 V | 0.523 mA | 11.63 V | 12.11 dB | 2.07 Vpk |
| **18 V** | **0.477 mA** | **10.37 V** | **12.04 dB** | **1.91 Vpk** |
| 15 V | 0.409 mA | 8.46 V | 11.92 dB | 1.65 Vpk |
| 12 V | 0.342 mA | 6.53 V | 11.77 dB | 1.25 Vpk |
| 9 V | 0.276 mA | 4.58 V | 11.57 dB | 0.83 Vpk |

Fra 9 e 24 V il guadagno si sposta di 0.66 dB e a variare è solo l'headroom. Per me è il comportamento giusto: si consuma il margine, non cambia il timbro. Il circuito funziona anche se per sbaglio lo si attacca a un alimentatore da pedaliera da 9 V.

---

## Filtro di alimentazione del blocco 1

Lo stadio a JFET ha una reiezione dell'alimentazione modesta. Il JFET si comporta da generatore di corrente con $r_o = 1/(\lambda I_d) = 864$ kΩ, quindi il disturbo sull'alimentazione arriva al drain partito fra `Rd` e $r_o$:

$$\text{PSRR} = \frac{R_d}{R_d + r_o} = \frac{16}{880} = -34.8\ \text{dB}$$

Con l'alimentazione esterna il problema peggiora, perché `Rd` è più che raddoppiata. Una cella RC che alimenta solo il blocco 1 costa due componenti:

| filtro | polo | attenuazione a 100 Hz | caduta |
|---|---|---|---|
| 470 Ω + 100 µF | 3.39 Hz | −29 dB | 0.22 V |
| **1 kΩ + 100 µF** | **1.59 Hz** | **−36 dB** | **0.46 V** |
| 1 kΩ + 220 µF | 0.72 Hz | −43 dB | 0.46 V |

Ho scelto la riga centrale. `R_filt` va dai 18 V a un nodo nuovo (`VF`), su quel nodo c'è `C_filt` verso massa, e da lì prendono l'alimentazione `Rd` e `R_G1`, che sono le uniche due cose del blocco 1 collegate al positivo.

Gli operazionali dei blocchi 2 e 3 restano sui 18 V non filtrati. Hanno una reiezione loro, e farli passare dal filtro vorrebbe dire 8 mA su 1 kΩ, cioè otto volt persi.

---

## Blocco 2

Nessun componente cambia. VMID sale da sola a 9 V, perché è il punto medio di due resistenze uguali.

Il vincolo che aveva motivato la revisione sparisce. Il modo comune del TL072 va da $V^- + 4$ V al rail positivo: a 18 V diventa 4÷18 V, e con VMID a 9 V restano 5 V di margine verso il basso invece di 0.5. Il buffer smette di essere il collo di bottiglia della catena.

Cambiano due numeri, perché l'impedenza d'uscita del blocco 1 passa da 6.8 a 16 kΩ:

| | 9 V | 18 V |
|---|---|---|
| Perdita d'inserzione del potenziometro | 0.571 dB | 1.29 dB |
| Impedenza massima al cursore, $(R_{pot}+R_{out})/4$ | 26.7 kΩ | 29.0 kΩ |
| Rumore termico corrispondente | 21.0 nV/√Hz | 21.9 nV/√Hz |

I valori aggiornati sono riportati in `02_Volume_Buffer/README.md`.

---

## Blocco 3

La rete di equalizzazione lavora tutta in alternata e la sua risposta non dipende dall'alimentazione, quindi non cambia niente. Migliora solo l'headroom: l'uscita del TL072 arriva a circa ±7.5 V attorno a VMID invece di ±3.0 V.

Andava invece rivisto il guadagno di recupero. Con il blocco 1 a 10.75 dB invece che a 4.01, i 9.63 dB dello stadio C portavano la catena a oltre 20 dB. Il valore di `RF` andava deciso conoscendo la sensibilità d'ingresso della Daisy Seed; nella versione per la millefori è 68 kΩ, e i dettagli sono in `03_Equalizzatore/README.md`.

---

## Alimentazione

Con un alimentatore esterno a 18 V il charge pump non serve più. Uso un Donner DP-2, centro negativo.

| funzione | componente |
|---|---|
| Alimentatore | 18 V continui **regolati**, ≥ 100 mA |
| Protezione contro l'inversione di polarità | 1N5817 Schottky in serie al positivo |
| Filtro d'ingresso | 100 µF, 35 V |
| Presa | 2.1 mm da pannello |

**L'alimentatore deve essere regolato.** Uno non regolato marcato 18 V, con gli 8 mA che assorbe questo circuito, arriva a 24÷28 V. Il circuito lo sopporta (vedi la tabella sopra), ma gli elettrolitici da 25 V no.

Quando il preamp avrà un contenitore, la polarità va scritta accanto alla presa: non c'è una pedaliera da rispettare, quindi la scelta è libera ed è facile dimenticarla.

### Se in futuro servisse il funzionamento a pila

Un charge pump raddoppiatore (`TC1044S` o `ICL7660S`, la versione S per i 12 V di tensione massima) con due Schottky e due condensatori da 10 µF fornisce $2V^+ - 2V_f$, cioè 17.4 V da una pila da 9 V. Il piedino BOOST va collegato a V+: senza, l'oscillatore lavora attorno ai 10 kHz, in piena banda audio.

---

## Misure a 18 V

`VALIDAZIONE_hardware.md` documenta la versione a 9 V e resta valido così com'è. Le misure a 18 V le tengo separate, perché il confronto fra la versione a 9 V misurata, la previsione a 18 V fatta prima di montare e la versione a 18 V misurata è un esperimento a sé: dice quanto il modello riesce a prevedere un circuito non ancora costruito.

Punto di lavoro misurato sulla breadboard a 18 V, con il J201 n. 6:

| punto | previsto | misurato |
|---|---|---|
| rotaia dopo il 1N5817 | — | ≈ 17.9 V |
| `VF` | — | ≈ 17.3 V |
| gate (sul + di `C_BIAS`) | 1.636 V | ≈ 1.58 V |
| source | 1.574 V | ≈ 1.65 V |
| drain | 10.37 V | ≈ 9.0 V |
| corrente di riposo | 0.477 mA | ≈ 0.51 mA |

Il drain più basso del previsto si spiega quasi tutto con due cose: la previsione partiva da 18 V pieni su `Rd`, mentre dopo il diodo e il filtro restano circa 17.3 V, e la corrente dell'esemplare montato è più alta di circa il 6 %. Rifacendo il conto con `VF` = 17.3 V, 0.507 mA e `Rd` misurata di 16.47 kΩ si ottengono circa 8.95 V.

Sulla catena completa il guadagno misurato è +20.5 dB contro i +20.4 dB simulati. Le altre misure sono in `03_Equalizzatore/README.md`.
