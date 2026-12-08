# Modifiche al blocco 1: foglio di lavoro

Questo è il foglio che ho usato per portare il blocco 1 ai valori per 18 V. L'ho scritto in modo che bastasse da solo, senza dover aprire il resto del progetto. La modifica è stata fatta e ora il circuito funziona a 18 V con l'alimentatore esterno; i calcoli e le misure a 18 V sono in [`ALIMENTAZIONE_18V.md`](ALIMENTAZIONE_18V.md). Lo tengo come traccia della configurazione intermedia e della procedura.

---

## 1. Contesto

Il preamplificatore per basso ha un'architettura ibrida: la catena analogica è progettata per la massima fedeltà, e la non linearità di tipo valvolare la fa un DSP a valle. Quando ho scritto questo foglio la situazione era questa:

| blocco | funzione | stato al momento della modifica |
|---|---|---|
| **1** | stadio d'ingresso a JFET, common source con degenerazione di source | montato e misurato a 9 V |
| **2** | controllo di volume passivo + buffer a operazionale | montato |
| **3** | equalizzatore Baxandall a 3 bande + guadagno di recupero | validato in simulazione, non ancora montato |

Tutto era su breadboard, alimentato da una pila da 9 V.

Lo scopo era portare il blocco 1 ai valori dei componenti previsti per i 18 V restando ancora a 9 V, perché l'alimentatore non era ancora arrivato. La configurazione intermedia funziona ed è un punto di verifica in più del modello.

---

## 2. Collegamenti del blocco 1

Il JFET è un MMBFJ201 (J201 in SOT-23) montato su un adattatore a passo 2.54. Piedinatura sull'adattatore: 1 = drain, 2 = source, 3 = gate. Il gate è il piedino isolato sul lato opposto.

| componente | valore | un capo | l'altro capo |
|---|---|---|---|
| `Cin` | 100 nF film | jack d'ingresso | nodo **A** |
| `Rgs` | 2.2 kΩ | nodo **A** | **gate** del JFET |
| `Cg` | 220 pF C0G | **gate** | massa |
| `R_G` | 2.2 MΩ | nodo **A** | nodo **B** |
| `R_G1` | 470 kΩ | nodo **B** | **V+F** *(vedi §4)* |
| `R_G2` | **47 kΩ** ← modificata | nodo **B** | massa |
| `C_BIAS` | 10 µF elettrolitico | nodo **B** | massa *(negativo a massa)* |
| `Rd` | **16 kΩ** ← modificata | **drain** | **V+F** |
| `Rs` | 3.3 kΩ | **source** | massa |
| `Cout` | 1 µF film | **drain** | uscita, verso il blocco 2 |

Il nodo **A** è l'ingresso in alternata dopo il condensatore di accoppiamento. Il nodo **B** è la polarizzazione del gate, bypassata in alternata da `C_BIAS`.

---

## 3. Le modifiche

| | valore prima | valore nuovo |
|---|---|---|
| `R_G2` | 100 kΩ | **47 kΩ** |
| `Rd` | 6.8 kΩ | **16 kΩ** = 15 kΩ + 1 kΩ **in serie** |
| `R_filt` | non presente | **1 kΩ**, nuova |
| `C_filt` | non presente | **100 µF elettrolitico**, nuovo |

Il resto non cambia.

`R_G1` e `R_G2` danno la tensione di gate come frazione dell'alimentazione. Con 470 k / 100 k, a 18 V il gate andrebbe a 3.16 V invece di 1.58: la corrente raddoppierebbe, il drain scenderebbe a due volt e il JFET finirebbe in zona triodo. Il rapporto deve passare da 5.7 a circa 11, da cui la 47 kΩ.

`Rd` cambia perché con l'alimentazione doppia raddoppia anche l'escursione disponibile al drain, e per mantenere il clipping simmetrico va riscalata. 16 kΩ è il valore che pareggia l'escursione verso l'alto e verso il basso.

---

## 4. Il filtro di alimentazione

Sulla breadboard serve una colonna libera vicino al blocco 1, che qui chiamo **V+F**.

| componente | un capo | l'altro capo |
|---|---|---|
| `R_filt` 1 kΩ | rotaia **+** | colonna **V+F** |
| `C_filt` 100 µF | colonna **V+F** | rotaia **−** *(negativo dell'elettrolitico verso massa)* |
| `Rd` | colonna **V+F** | drain |
| `R_G1` | colonna **V+F** | nodo B |

`Rd` e `R_G1` vanno spostate dalla rotaia positiva alla colonna V+F.

Sulla rotaia positiva non filtrata restano invece gli operazionali dei blocchi 2 e 3 e il partitore che genera VMID (due resistenze da 22 kΩ e un condensatore da 100 µF). Se VMID venisse dal nodo filtrato si sposterebbe insieme alla caduta sul filtro, e non sarebbe più la metà dell'alimentazione. Gli operazionali non li filtro perché assorbono circa 8 mA, che su 1 kΩ farebbero otto volt.

Il filtro serve perché lo stadio a JFET ha una reiezione dell'alimentazione modesta. Il JFET si comporta da generatore di corrente con resistenza d'uscita $r_o = 1/(\lambda I_d) \approx 860$ kΩ, quindi il disturbo sull'alimentazione arriva al drain partito fra `Rd` e $r_o$:

$$\text{PSRR} = \frac{R_d}{R_d + r_o} = \frac{16}{876} \approx -34.8\ \text{dB}$$

La cella `R_filt`/`C_filt` ha un polo a 1.6 Hz e aggiunge circa 36 dB di attenuazione a 100 Hz. A 9 V la caduta è di 0.28 V.

---

## 5. Cosa misurare dopo la modifica

Con la pila da 9 V collegata, tutte le tensioni rispetto a massa, multimetro in continua:

| punto | atteso |
|---|---|
| rotaia **+** | tensione della pila, tipicamente 8.5 ÷ 9.5 V |
| colonna **V+F** | ≈ **0.28 V in meno** della rotaia + |
| nodo **B** (gate, lato partitore) | **0.79 V** |
| **source** del JFET | **0.90 V** |
| **drain** del JFET | **4.37 V** |
| VMID (blocco 2) | metà della rotaia +, **invariata** |

La corrente di riposo attesa è 0.272 mA, e si ricava dalla tensione di source divisa per `Rs`: $0.898 / 3300$.

Confronto fra la configurazione di prima, quella intermedia e quella a 18 V:

| grandezza | prima | dopo la modifica | in futuro a 18 V |
|---|---|---|---|
| V+F | 9.00 V | 8.72 V | 17.7 V |
| gate | 1.579 V | **0.793 V** | 1.61 V |
| source | 1.524 V | **0.898 V** | 1.574 V |
| drain | 5.860 V | **4.368 V** | 10.37 V |
| corrente | 0.462 mA | **0.272 mA** | 0.477 mA |
| guadagno sul carico da 100 kΩ | 4.01 dB | **10.24 dB** | 10.75 dB |
| clipping in ingresso | 1.85 Vpk | **0.97 Vpk** | 1.91 Vpk |

Nella configurazione intermedia il guadagno più che raddoppia, perché `Rd` è più che raddoppiata mentre la degenerazione resta; l'headroom invece si dimezza, perché il bilancio di tensione è ancora quello dei 9 V. A 18 V l'headroom torna quello di prima e il guadagno resta alto.

---

## 6. Il modello usato per la previsione

I numeri vengono dalla soluzione in forma chiusa dell'equazione del punto di lavoro, con il modello del JFET caratterizzato su questo esemplare:

```
V_p  = -0.6048 V
beta =  1.0490 mA/V²
λ    =  2.5 mS
```

L'equazione risolta è

$$I_d = \beta\,(V_g - I_d R_s - V_p)^2\,(1 + \lambda V_{ds})$$

con $V_g = V_{+F} \cdot \dfrac{47}{470 + 47}$ e $V_{ds} = V_{+F} - I_d(R_d + R_s)$.

Per il guadagno, con il potenziometro di volume da 100 kΩ che carica il drain:

$$A_v = \frac{g_m \,(R_d \parallel 100\text{k})}{1 + g_m R_s}, \qquad g_m = 2\beta V_{ov}(1 + \lambda V_{ds})$$

---

## 7. Avvertenze

**Nella configurazione intermedia non superare 0.8 Vpk all'ingresso.** L'headroom è di 0.97 Vpk, e oltre quel livello si misura il clipping invece della distorsione dello stadio.

Il condensatore da 25 V va bene solo a 9 V. Per i 18 V `C_filt` va sostituito con uno da 35 V o più.

`C_filt` e `C_BIAS` sono elettrolitici: la fascia chiara con il segno meno va verso massa.

---

## 8. Errori di misura già fatti su questo montaggio

Sono errori che ho fatto davvero durante il montaggio precedente e che mi sono costati ore. Conviene rileggerli prima di cominciare.

- Il multimetro scrive `0L` per circuito aperto, non zero. Su alcuni display compare come `.0L`, ed è facile trascriverlo come uno zero e ribaltare la diagnosi.
- Il cicalino non è affidabile sui nodi con un elettrolitico. All'inizio il condensatore è scarico e fa da cortocircuito, quindi il cicalino suona sempre. Su quei nodi si misura in ohm e si guarda se il numero sale: se sale è il condensatore che si carica, non un corto.
- In ohm il multimetro eroga una corrente sua, quindi carica i condensatori anche a circuito spento. Non è un guasto.
- Un nodo scollegato, misurato verso massa, legge circa 0 V, perché niente lo pilota e il voltmetro lo scarica. Zero volt non dimostrano che il collegamento ci sia.
- Bisogna toccare il metallo del reoforo, non il foro accanto. Un foro della rotaia può essere a massa mentre il reoforo che dovrebbe starci dentro non fa contatto. Mi ha nascosto un guasto per mezz'ora.
- Su molte breadboard le rotaie di alimentazione si interrompono a metà, attorno alla colonna 30, e vanno ponticellate. Conviene verificarlo col cicalino da un capo all'altro prima di dare la colpa al circuito.
- Le file `a–e` e `f–j` della stessa colonna sono nodi diversi, separati dal canale centrale. Due reofori nella stessa colonna ma su lati opposti non sono collegati.
- Per il JFET non va usata la modalità diodo fra drain e source. Il multimetro forza circa 1 mA, più dell'IDSS del J201, e un esemplare sano legge `0L`. Si misura in ohm.
- Un gate flottante rende le letture instabili: derivano nel tempo e reagiscono alla mano che si avvicina o a una corrente d'aria. Se una misura si muove da sola, il primo sospetto è un nodo aperto, non lo strumento.

---

## 9. Procedura

1. Staccare la pila.
2. Sostituire `R_G2` con la 47 kΩ.
3. Sostituire `Rd` con 15 kΩ + 1 kΩ in serie.
4. Montare `R_filt` e `C_filt`, e spostare `Rd` e `R_G1` sulla colonna V+F.
5. Prima di ricollegare la pila, verificare col cicalino che la colonna V+F non suoni verso la rotaia positiva. Se suona, `R_filt` è cortocircuitata o montata male. Attenzione al condensatore: passare in ohm e guardare se il numero sale.
6. Collegare la pila e misurare i punti della tabella del §5 in quest'ordine: rotaia +, V+F, gate, source, drain. Il primo valore che non torna dice dove fermarsi.
7. Solo se tornano tutti e cinque, passare alle misure in alternata.
