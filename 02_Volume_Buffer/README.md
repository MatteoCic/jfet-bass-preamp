# Blocco 2: volume e buffer

Un controllo di volume passivo seguito da un inseguitore di tensione. Sta fra il blocco 1 e l'equalizzatore e serve a disaccoppiarli.

---

## Perché serve il buffer

Il blocco 1 esce dal drain, con un'impedenza pari a `Rd` = 6.8 kΩ. Se il volume fosse l'ultimo elemento della catena andrebbe bene così, ma dopo c'è un equalizzatore con impedenza d'ingresso finita, e un potenziometro caricato non segue più la sua legge di attenuazione.

Ho calcolato l'errore con un carico da 100 kΩ attaccato direttamente al cursore:

| posizione $x$ | attenuazione ideale | con carico 100 kΩ | errore |
|---|---|---|---|
| 0.1 | −20.57 dB | −21.33 dB | −0.75 dB |
| 0.3 | −11.03 dB | −12.73 dB | −1.70 dB |
| **0.53** | −6.09 dB | −8.14 dB | **−2.06 dB** |
| 0.7 | −3.67 dB | −5.55 dB | −1.88 dB |
| 0.9 | −1.49 dB | −2.64 dB | −1.15 dB |

I due decibel persi si recupererebbero facilmente altrove. Il guaio è che l'errore cambia lungo la corsa: zero agli estremi, massimo a metà. Il carico quindi deforma la legge del potenziometro, e un logaritmico scelto per dare una progressione uniforme all'orecchio smette di darla. Questo a valle non si corregge.

Con il buffer il problema sparisce. L'ingresso a JFET del TL072 ha un'impedenza dell'ordine di $10^{12}$ Ω, il cursore lavora praticamente a vuoto e la legge resta quella del componente.

---

## Topologia

Il fondo del potenziometro va a VMID e non a massa, e questo semplifica parecchio il blocco. VMID fa due lavori: è il riferimento in alternata, perché `C_MID` la porta a massa dinamicamente, ed è la polarizzazione in continua dell'ingresso dell'operazionale. Il cursore si trova già alla tensione giusta, quindi fra potenziometro e operazionale non serve nessun condensatore di accoppiamento.

C'è anche un vantaggio meccanico. Entrambi gli estremi della pista stanno a 4.5 V in continua, quindi sul potenziometro non scorre corrente continua, ed è questo che evita il fruscio quando la pista comincia a consumarsi.

Il buffer è a guadagno unitario. Il guadagno della catena fin qui resta quello del blocco 1; l'amplificazione vera la faccio più a valle, dove l'headroom costa poco.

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

Il potenziometro ha una perdita d'inserzione di 0.571 dB, dovuta al partitore $100/(100 + 6.8)$ fra `Rd` e la resistenza totale della pista.

---

## Impedenza vista dal buffer

Dal lato del buffer il cursore presenta il parallelo fra la parte inferiore della pista e la parte superiore in serie all'impedenza d'uscita del blocco 1. Risolvendo in $x$ si trova il massimo:

$$Z_{w,max} = \frac{R_{pot} + R_{out}}{4} = \frac{100 + 6.8}{4} = 26.7\ \text{k}\Omega$$

che cade a $x = 0.534$. La simulazione dà lo stesso valore al terzo decimale.

Questo numero mi interessa per due ragioni. È l'impedenza che genera rumore termico all'ingresso del buffer: 26.7 kΩ fanno 21 nV/√Hz, e a metà corsa è il contributo di rumore più grande di tutto il blocco. Ed è anche l'impedenza che, con la capacità d'ingresso dell'operazionale, fissa un polo passa-basso; con i 3 pF tipici del TL072 cade a 2 MHz, quindi non ha importanza.

---

## Il limite del TL072 a 9 V

Questo vincolo il blocco lo eredita dall'alimentazione a pila, ed è più stretto di quanto sembri a prima vista.

Il modo comune del TL072 arriva fino al rail positivo ma si ferma circa 4 V sopra quello negativo. È un comportamento tipico degli ingressi a JFET, ed è asimmetrico. Con alimentazione singola a 9 V e massa sul negativo, l'intervallo utile va da 4 V a 9 V.

Siccome il buffer è un inseguitore, la tensione di modo comune è il segnale stesso. Con VMID a 4.5 V restano 0.5 V di margine verso il basso, contro 4.5 V verso l'alto.

| | limite |
|---|---|
| escursione massima del blocco 1 dopo il potenziometro | ≈ 3.2 Vpk |
| escursione dell'uscita del TL072 (a ~1.5 V dai rail) | ≈ 3.0 Vpk |
| **modo comune all'ingresso del TL072** | **≈ 0.5 Vpk** |

Il collo di bottiglia della catena è quindi il buffer, con circa 16 dB di svantaggio rispetto allo stadio prima. E quando si supera il limite inferiore di modo comune, i TL07x possono invertire la fase dell'uscita invece di limitare dolcemente, che è il modo peggiore di rompersi.

Va detto che quei 4 V sono un limite garantito, non tipico. Gli esemplari reali di solito scendono molto di più, ed è per questo che tanti pedali usano il TL072 a 9 V senza problemi evidenti. Però un progetto che funziona solo grazie al margine non dichiarato dal costruttore non lo posso verificare.

Le vie d'uscita che vedo, in ordine di preferenza:

1. Alimentare a 18 V con il charge pump già previsto per il blocco 1. VMID sale a 9 V, il modo comune diventa 4–18 V e restano 5 V di margine verso il basso. Questa risolve anche il vincolo di guadagno del primo stadio.
2. Sostituire il TL072 con un operazionale con ingresso rail-to-rail, restando a 9 V.
3. Spostare VMID verso l'alto. Si guadagna margine di modo comune ma lo si perde sull'escursione d'uscita, quindi il problema si sposta e basta.

Ho scelto la prima, ma con un alimentatore esterno a 18 V al posto del charge pump. Il blocco 2 non cambia nessun componente: VMID sale da sola a circa 9 V perché è il punto medio di due resistenze uguali, e il buffer smette di essere il collo di bottiglia.

Cambiano invece due numeri, perché l'impedenza d'uscita del blocco 1 passa da 6.8 a 16 kΩ:

| | 9 V | 18 V |
|---|---|---|
| Perdita d'inserzione del potenziometro | 0.571 dB | 1.29 dB |
| Impedenza massima al cursore, $(R_{pot}+R_{out})/4$ | 26.7 kΩ | 29.0 kΩ |
| Rumore termico corrispondente | 21.0 nV/√Hz | 21.9 nV/√Hz |

I valori delle sezioni precedenti si riferiscono al progetto a 9 V.

---

## Stato della validazione

| | |
|---|---|
| Simulazione `.op` | verificata: VMID, cursore e uscita dell'operazionale tutti a 4.5 V |
| Simulazione `.ac` | verificata con `.step` su sette posizioni del potenziometro |
| Breadboard a 9 V | continua verificata |
| Breadboard a 18 V | continua verificata, insieme al resto della catena |

Il primo montaggio, con la pila a 9.53 V:

| nodo | atteso | misurato |
|---|---|---|
| VMID | 4.77 V | 4.8 V |
| cursore | 4.77 V | 4.8 V |
| uscita del buffer | 4.77 V | 4.8 V |
| alimentazione positiva del TL072 | 9.53 V | 9.53 V |

A 18 V, con la rotaia a circa 17.9 V dopo il diodo di protezione, VMID e l'uscita del buffer stanno entrambe a circa 8.9 V. Nella versione su millefori il potenziometro A100K resta fuori dalla scheda, come gli altri comandi, e si collega con tre fili. Le carcasse dei potenziometri conviene metterle a massa: il ronzio misurato cala di 4.5 dB.

Il 6/11/2026 ho misurato in REW la legge del volume sulla catena completa a 18 V. Le curve non le ho salvate, i numeri sì; sono letti dal grafico di REW, e le curve sono da rifare sulla millefori. La pista del potenziometro misura 99.5 kΩ.

| resistenza fra cursore e linguetta 1 | attenuazione misurata | prevista |
|---|---|---|
| 99.2 kΩ (massimo) | ≈ 0 dB | 0 dB |
| 51.1 kΩ | −6.0 dB | −5.8 dB |
| 18.04 kΩ | −15.0 dB | −14.8 dB |
| 9.36 kΩ | −21.7 dB | −20.5 dB |

Le altre misure sulla catena completa sono nel README del blocco 3.

---

## File

| | |
|---|---|
| `Blocchi_1e2.asc` | blocco 1 e blocco 2 in cascata; `.op` e `.ac` con `.step` sul potenziometro |

Ho simulato i due blocchi insieme perché l'impedenza d'uscita del blocco 1 entra nel dimensionamento del partitore: separandoli i risultati sarebbero sbagliati.
