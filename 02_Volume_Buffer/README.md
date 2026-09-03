# Blocco 2 — Volume e buffer

Controllo di volume passivo seguito da un inseguitore di tensione. Sta fra il blocco 1 e l'equalizzatore, e il suo compito è disaccoppiare i due.

---

## Perché esiste

Il blocco 1 esce dal drain, quindi con un'impedenza pari a `Rd` = 6.8 kΩ. Se il volume fosse l'ultimo elemento della catena il problema non si porrebbe, ma a valle c'è un equalizzatore con impedenza d'ingresso finita, e un potenziometro caricato non attenua più secondo la propria legge.

L'entità dell'errore, con un carico da 100 kΩ applicato direttamente al cursore:

| posizione $x$ | attenuazione ideale | con carico 100 kΩ | errore |
|---|---|---|---|
| 0.1 | −20.57 dB | −21.33 dB | −0.75 dB |
| 0.3 | −11.03 dB | −12.73 dB | −1.70 dB |
| **0.53** | −6.09 dB | −8.14 dB | **−2.06 dB** |
| 0.7 | −3.67 dB | −5.55 dB | −1.88 dB |
| 0.9 | −1.49 dB | −2.64 dB | −1.15 dB |

Il punto non è la perdita in sé — due decibel si recuperano altrove — ma il fatto che **l'errore cambia lungo la corsa**: è nullo agli estremi e massimo a metà. Il carico non attenua la legge del potenziometro, la deforma. Un potenziometro logaritmico scelto per avere una progressione uniforme all'orecchio smette di averla, e il difetto non è correggibile a valle.

Il buffer elimina il problema alla radice: l'ingresso a JFET del TL072 presenta un'impedenza dell'ordine di $10^{12}$ Ω, quindi il cursore lavora di fatto a vuoto e la legge resta quella del componente.

---

## Topologia

**Il fondo del potenziometro torna a VMID, non a massa.** È la scelta che semplifica il blocco. VMID è insieme il riferimento in alternata — perché `C_MID` la porta a massa dinamicamente — e il punto di polarizzazione in continua dell'ingresso dell'operazionale. Il cursore si trova quindi già alla tensione giusta, e fra potenziometro e operazionale non serve alcun condensatore di accoppiamento.

C'è anche un vantaggio meccanico: **sul potenziometro non scorre corrente continua**, perché entrambi i suoi estremi stanno a 4.5 V in continua. È la condizione che evita il fruscio quando la pista si consuma.

**Guadagno unitario.** Il blocco non amplifica: il guadagno della catena resta quello del blocco 1. L'amplificazione vera è collocata a valle, dove l'headroom costa poco.

---

## Dimensionamento

| componente | valore | criterio |
|---|---|---|
| `R1`/`R2` | 22 k / 22 k | partitore di VMID; 11 kΩ di impedenza, abbastanza bassa da essere silenziosa e abbastanza alta da non pesare sul consumo |
| `C_MID` | 100 µF | polo a **0.145 Hz** sugli 11 kΩ del partitore |
| potenziometro | 100 kΩ log (A100K) | compromesso fra il carico su `Rd` e il rumore termico del cursore |
| `Rout` | 100 Ω | isola l'uscita dalla capacità del cavo, che altrimenti entra nell'anello di reazione |
| `Cb` | 1 µF | polo a **1.75 Hz** sul carico da 100 kΩ |
| `Rterm` | 1 MΩ | scarica `Cb` quando l'uscita è scollegata, per evitare il transiente all'inserimento del jack |

L'inserzione del potenziometro costa **0.571 dB**, essendo $100/(100 + 6.8)$ il partitore fra `Rd` e la resistenza totale della pista.

---

## Impedenza vista dal buffer

Il cursore presenta al buffer il parallelo fra la parte inferiore della pista e la parte superiore in serie all'impedenza d'uscita del blocco 1. Il massimo si trova risolvendo in $x$:

$$Z_{w,max} = \frac{R_{pot} + R_{out}}{4} = \frac{100 + 6.8}{4} = 26.7\ \text{k}\Omega$$

raggiunto a $x = 0.534$. La simulazione lo conferma al terzo decimale.

Il valore conta per due motivi. È l'impedenza che genera rumore termico all'ingresso del buffer — 26.7 kΩ danno 21 nV/√Hz, che a metà corsa è il contributo di rumore dominante dell'intero blocco. Ed è l'impedenza che, insieme alla capacità d'ingresso dell'operazionale, fissa il polo passa-basso: con i 3 pF tipici del TL072 il taglio cade a 2 MHz, quindi irrilevante.

---

## Il limite del TL072 a 9 V

Questo è il vincolo che il blocco eredita dall'alimentazione a pila, ed è più stretto di quanto sembri.

L'intervallo di modo comune del TL072 arriva fino al rail positivo, ma **si ferma circa 4 V sopra il rail negativo**. È il comportamento tipico degli ingressi a JFET, ed è asimmetrico. Con alimentazione singola a 9 V e massa sul terminale negativo, l'intervallo utile va quindi da **4 V a 9 V**.

Il buffer è un inseguitore, quindi la sua tensione di modo comune coincide con il segnale. Con VMID a 4.5 V restano **0.5 V di margine verso il basso**, contro i 4.5 V verso l'alto.

| | limite |
|---|---|
| escursione massima del blocco 1 dopo il potenziometro | ≈ 3.2 Vpk |
| escursione dell'uscita del TL072 (a ~1.5 V dai rail) | ≈ 3.0 Vpk |
| **modo comune all'ingresso del TL072** | **≈ 0.5 Vpk** |

Il buffer è il collo di bottiglia della catena con circa **16 dB di svantaggio** rispetto allo stadio che lo precede. E la modalità di guasto è sgradevole: superato l'intervallo di modo comune verso il basso, gli operazionali della famiglia TL07x possono invertire la fase dell'uscita anziché limitare dolcemente.

Va detto che i 4 V sono un limite **garantito**, non tipico: gli esemplari reali arrivano abitualmente molto più in basso, ed è il motivo per cui innumerevoli pedali usano il TL072 a 9 V senza problemi apparenti. Ma un progetto che funziona solo grazie al margine non dichiarato del costruttore non è un progetto verificabile.

**Tre vie d'uscita, in ordine di preferenza:**

1. **Alimentazione a 18 V** con il charge pump già previsto per il blocco 1. VMID sale a 9 V, l'intervallo di modo comune diventa 4–18 V, e restano 5 V verso il basso. Risolve insieme questo problema e il vincolo di guadagno del primo stadio.
2. **Operazionale con ingresso rail-to-rail** al posto del TL072, mantenendo i 9 V.
3. **VMID asimmetrica**, spostata verso l'alto. Guadagna margine di modo comune ma lo perde sull'escursione d'uscita: non risolve, sposta.

La misura che decide è il test di headroom sul circuito montato — alzare il segnale finché qualcosa cede, e verificare quale dei tre limiti della tabella si presenta per primo.

---

## Stato della validazione

| | |
|---|---|
| Simulazione `.op` | verificata: VMID, cursore e uscita dell'operazionale tutti a 4.5 V |
| Simulazione `.ac` | verificata con `.step` su sette posizioni del potenziometro |
| Montaggio su breadboard | **continua verificata** |
| Misure in alternata | **da fare** |

Punto di lavoro misurato sul circuito montato, con pila da 9.53 V:

| nodo | atteso | misurato |
|---|---|---|
| VMID | 4.77 V | 4.8 V |
| cursore | 4.77 V | 4.8 V |
| uscita del buffer | 4.77 V | 4.8 V |
| alimentazione positiva del TL072 | 9.53 V | 9.53 V |

Le misure in alternata attendono il potenziometro A100K, non ancora reperito. Nel frattempo la pista è emulata con coppie di resistenze fisse.

---

## File

| | |
|---|---|
| `Blocchi_1e2.asc` | blocco 1 e blocco 2 in cascata; `.op` e `.ac` con `.step` sul potenziometro |

La simulazione comprende entrambi i blocchi perché l'impedenza d'uscita del blocco 1 entra nel dimensionamento del partitore, e separarli darebbe risultati sbagliati.
