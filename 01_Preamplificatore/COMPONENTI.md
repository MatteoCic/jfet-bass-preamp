# Distinta componenti — Blocco 1

Componenti effettivamente ordinati per realizzare lo stadio d'ingresso.
La colonna **rif.** rimanda alle sigle dello [schematico](schematico.png).

---

## Componenti dello stadio

| rif. | valore / funzione | codice | produttore | fornitore | qtà |
|---|---|---|---|---|---|
| `J1` | JFET N-channel, SOT-23 | MMBFJ201 | onsemi | TME | 25 |
| `R_G` | 2.2 MΩ, film metallico, ±1 %, 400 mW | MBA02040C2204FCT00 | Vishay | TME | 10 |
| `Rgs` | 2.2 kΩ, film metallico, ±1 % | — | — | kit resistenze | — |
| `Rd` | 6.8 kΩ, film metallico, ±1 % | — | — | kit resistenze | — |
| `Rs` | 3.3 kΩ, film metallico, ±1 % | — | — | kit resistenze | — |
| `R_G1` | 470 kΩ, film metallico, ±1 % | — | — | kit resistenze | — |
| `R_G2` | 100 kΩ, film metallico, ±1 % | — | — | kit resistenze | — |
| `Cin` | 100 nF film poliestere, 63 V, ±10 % | R82DC3100DQ50K | KEMET | TME | 10 |
| `Cout` | 1 µF film poliestere, 100 V, ±5 % | MKS2D041001K00JO00 | WIMA | TME | 5 |
| `Cg` | 220 pF ceramico **C0G/NP0**, 50 V, ±5 % | CT40805N221J500F3R | SR Passives | TME | 10 |
| `C_BIAS` | 10 µF elettrolitico, 50 V | EWH1HM100D11X25T | Aishi | TME | 25 |

## Alimentazione e collaudo

| rif. | funzione | codice | produttore | fornitore | qtà |
|---|---|---|---|---|---|
| `C_TEST` | 100 µF elettrolitico, 25 V — bypass di `Rs` per l'esperimento sulla terza armonica | EWH1EV101E11OT | Aishi | TME | 20 |
| — | 100 nF ceramico X7R, 50 V — disaccoppiamento alimentazione | C315C104M5U5TA7303 | KEMET | TME | 10 |
| — | Clip per pila 9 V (6F22/6LR61), fili 150 mm | BS-IC | COMF | TME | 10 |
| — | Jack 6.35 mm mono da pannello | 11095 | Goobay | TME | 2 |

## Montaggio

| funzione | codice | produttore | fornitore | qtà |
|---|---|---|---|---|
| Adattatori SOT-23 → passo 2.54 mm, piedini inclusi (10 pz/kit) | SMD Converter kit, art. 1688 | GuitarPCB | Das Musikding | 3 kit |
| Kit assortito resistenze film metallico 1/4 W ±1 %, 30 valori, 850 pz | — | — | Temu | 1 |
| Zoccoli DIP-8, passo 2.54 mm | DS1009-08AT1NX | Connfly | TME | 20 |

> Il kit resistenze copre da 0 Ω a 1 MΩ. La 2.2 MΩ di `R_G` è fuori portata e va acquistata a parte.

## Blocchi successivi

| funzione | codice | produttore | fornitore | qtà |
|---|---|---|---|---|
| Operazionale doppio, PDIP-8 — buffer del blocco 2 | TL072CP | Texas Instruments | TME | 2 |

## Consumabili

| funzione | codice | produttore | fornitore | qtà |
|---|---|---|---|---|
| Flussante alla colofonia, ROL0 no-clean, senza alogeni | ART.AGT-033 | AG Termopasty | TME | 1 |

---

## Note

**Perché 25 JFET.** Servono a misurare IDSS e Vp su un campione statisticamente utile e a documentare la dispersione reale del lotto, non solo i limiti di catalogo.

**Il J201 in TO-92 non esiste più.** onsemi lo produce solo in SOT-23 (`MMBFJ201`). Se trovato come J201 TO-92 è probabile sia contraffatto.