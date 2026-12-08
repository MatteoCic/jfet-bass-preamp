# Blocco 3: equalizzatore, guadagno di recupero e uscita

Un equalizzatore a tre bande, uno stadio di guadagno e un partitore che adatta il livello all'ingresso della Daisy Seed, dove gira la parte digitale. Il blocco prende il segnale dal buffer del blocco 2 e lavora attorno a VMID (circa 9 V), come tutti gli operazionali della catena.

Le tre bande, misurate sulla breadboard:

| banda | tipo | frequenza | campo misurato |
|---|---|---|---|
| Bassi | shelving | 100 Hz | ±11.7 dB |
| Medi | campana | ~510 Hz | +12.3 / −12.5 dB |
| Alti | shelving | 3 kHz | ±11 dB |

In simulazione, con i valori di progetto, avevo ottenuto ±11.6 dB sui bassi, ±12.3 dB sui medi a 500 Hz con Q = 0.95 e ±11.3 dB sugli alti. Il centro dei medi misurato a circa 510 Hz non è uno scarto: 500 Hz è il valore con i componenti nominali, mentre con quelli effettivamente montati sulla breadboard il calcolo dà circa 515 Hz (vedi lo stadio B). Calcolo e misura concordano entro l'1 %.

---

## Struttura

Tre stadi in cascata, più l'uscita:

| stadio | funzione | operazionale |
|---|---|---|
| A | bassi e alti, Baxandall in configurazione invertente | IC1-B (U2) |
| B | medi, topologia differenziale | IC2-A (U4) |
| | giratore (induttanza simulata) | IC2-B (U3) |
| C | guadagno di recupero, invertente | IC3-A (U5) |
| uscita | `Cout3` e partitore `Ra`/`Rb` verso la Daisy | |

IC1-A fa il buffer del volume nel blocco 2. IC3-B è libera: ha il + a VMID e l'uscita collegata al −, così non oscilla e non disturba. Ogni TL072 ha un 100 nF fra il piedino 8 e massa, vicino al chip.

---

## Stadio A: bassi e alti

È il Baxandall classico. Le reti dei bassi e degli alti lavorano in parallelo e iniettano corrente nello stesso nodo di somma `VG` dell'operazionale. Ogni rete è simmetrica fra ingresso e uscita: vede la stessa impedenza dai due lati, per cui con il cursore al centro la risposta è piatta a ogni frequenza. Non c'è niente da tarare, la piattezza viene dalla topologia. In simulazione, con i tre comandi al centro, lo scostamento è di 10⁻¹⁴ dB.

Una conseguenza utile è che la tolleranza dei condensatori conta poco: sposta le frequenze di intervento, ma non la piattezza al centro.

| componente | valore | ruolo |
|---|---|---|
| `RB1` `RB2` | 33 kΩ | rete dei bassi |
| `CB` | 27 nF, fatto con 22 nF + 4.7 nF in parallelo | frequenza dei bassi |
| `RT1` `RT2` | 15 kΩ | rete degli alti |
| `CT` | 1.2 nF, fatto con 1 nF MPP + 220 pF C0G in parallelo | frequenza degli alti |
| `BASS`, `TREB` | 100 kΩ lineari (B100K) | comandi |

---

## Stadio B: i medi vogliono un'altra topologia

Questa è la cosa più interessante venuta fuori progettando il blocco.

Il medio si fa con un risonante serie in cui l'induttanza è simulata da un giratore, e il giratore sintetizza un'induttanza riferita verso massa. Se si mette la rete dei medi nello stadio invertente insieme a bassi e alti, la sua corrente finisce a massa invece che nel nodo di somma: la rete c'è, si vede nello schema, e non fa nulla. In simulazione il comando dei medi dava esattamente `+0.00 dB` di intervento.

Serve la topologia differenziale: il potenziometro sta fra i due ingressi dell'operazionale e il cursore va a massa attraverso il risonante serie. L'operazionale risponde a una differenza di tensione e non a una corrente, quindi il giratore può restare riferito a massa. Anche qui la piattezza al centro viene dalla simmetria. Gli equalizzatori grafici sono costruiti così per lo stesso motivo.

Il giratore realizza un'induttanza

$$L = R_{G1} \cdot R_{G2} \cdot C_G = 6.6\ \text{H}$$

che con `CS` = 15 nF risuona a 506 Hz.

Con i valori misurati dei componenti montati sulla breadboard (`CS` 14.7 nF, `RG1` 981 Ω, `RG2` 300.4 kΩ, `CG` 22 nF) l'induttanza vale 6.48 H e la risonanza cade a circa 515 Hz. La campana misurata è centrata a circa 510 Hz.

**Senza `Ccomp` lo stadio dei medi oscilla.** È successo sulla breadboard. `Ccomp` va in parallelo a `RM2`, con collegamenti cortissimi. Il valore previsto è 100 pF ceramico; anche la 220 pF usata sulla breadboard va bene ed è già provata stabile.

| componente | valore | ruolo |
|---|---|---|
| `RM1` `RM2` | 33 kΩ | rete dei medi |
| `Ccomp` | 100 pF C0G (oppure 220 pF) | compensazione, in parallelo a `RM2` |
| `CS` | 15 nF, fatto con 10 nF + 4.7 nF in parallelo | condensatore del risonante serie |
| `RD` | 8.2 kΩ | resistenza in serie al risonante, verso il giratore |
| `RG1` | 1 kΩ | giratore |
| `RG2` | 300 kΩ, verso VMID | giratore |
| `CG` | 22 nF | giratore |
| `MID` | 100 kΩ lineare (B100K) | comando |

Se in futuro volessi un semi-parametrico, basta sostituire `RG2` con 100 kΩ fissi più 470 kΩ variabili: `RG2` va da 100 a 570 kΩ e, siccome f₀ ∝ 1/√`RG2`, la frequenza centrale si sposta da 876 Hz a 367 Hz.

---

## Stadio C e uscita verso la Daisy

Lo stadio C è un invertente con `RI` = 33 kΩ e `RF` = 68 kΩ. L'ho fatto invertente apposta, per compensare l'inversione dello stadio A: così il blocco nel complesso non cambia la polarità del segnale.

Nel progetto iniziale `RF` era 100 kΩ, con un guadagno di recupero di +9.63 dB. Con il passaggio a 18 V il guadagno del blocco 1 calcolato sul potenziometro da 100 kΩ sale da 4.01 a 10.75 dB, e il valore di `RF` andava deciso conoscendo la sensibilità d'ingresso della Daisy. Il valore attuale è 68 kΩ: il rapporto 68/33 dà circa +6.3 dB.

Dopo lo stadio C il segnale passa per `Cout3`, che toglie la componente continua di VMID, e per il partitore `Ra`/`Rb` che lo riporta al livello accettato dalla Daisy:

| componente | valore |
|---|---|
| `Cout3` | 22 µF/35 V bipolare |
| `Ra` | 4.7 kΩ |
| `Rb` | 1.2 kΩ |

Valori attesi con volume al massimo ed EQ al centro:

| | |
|---|---|
| guadagno dall'ingresso all'uscita di U5 | ≈ +17 dB |
| guadagno dall'ingresso a `DSP`, con la Daisy da 30 kΩ | ≈ +2.9 dB |
| ingresso che porta la Daisy a fondo scala (3.6 Vpp) | ≈ 1.3 Vpk |
| massimo alla Daisy con U5 al limite (±7.5 V) | ≈ 1.5 Vpk |

Rispetto allo schema precedente `Ra` è passata da 3.9 a 4.7 kΩ e `Cout3` da 10 a 22 µF.

---

## Componenti

I condensatori che fissano le frequenze (`CB`, `CS`, `CG`) devono essere a film, mentre `CT` è un MPP in parallelo a un C0G. Un ceramico X7R può derivare del 15 % con la tensione applicata e del 10 % con la temperatura, e sposterebbe le frequenze in modo non ripetibile.

`CB`, `CS` e `CT` sono coppie in parallelo, perché i film si trovano su una serie E6 e 27 nF, 15 nF e 1.2 nF non esistono. Sono le stesse coppie già usate sulla breadboard.

[`COMPONENTI.md`](COMPONENTI.md) è la distinta scritta prima dell'ordine e in parte è superata: per esempio lì `RG2` è una 330 kΩ dal kit, mentre ora è una 300 kΩ. I valori attuali sono quelli riportati in questo README.

---

## Misure sulla catena completa

Ho misurato in REW la catena completa montata sulla breadboard (blocchi 1, 2 e 3): le curve dell'equalizzatore il 2/11/2026, la distorsione e la legge del volume il 6/11/2026.

<p align="center">
  <img src="circuito_completo.jpg" width="500"><br>
  <em>La catena completa sulla breadboard, con i potenziometri collegati a filo.</em>
</p>

Il banco era questo:

- generatore: l'uscita cuffie della M-Track, con la manopola su una posizione segnata, collegata a `Cin`. Non ho usato l'uscita principale perché è bilanciata, e con un jack mono (polo freddo a massa) distorceva da sola: H2 0.13 % già a −20 dBFS;
- punto di misura: l'uscita `OUT3`, dopo `Cout3` da 1 µF e `Rterm` da 1 MΩ, nella configurazione della breadboard, cioè con `RF` = 100.1 kΩ e senza il partitore `Ra`/`Rb`;
- fra `OUT3` e l'ingresso della M-Track un partitore 10 k/1 k (−20.8 dB), per non saturare l'ingresso, con il gain d'ingresso ricalibrato e salvato (`soundcard_gain3.cal`);
- riferimento: loopback con lo stesso cavo e lo stesso partitore, senza il preamp;
- REW 5.31.3 su CachyOS, driver Java su ALSA (`plughw`), 48 kHz.

Nei grafici l'asse verticale è etichettato SPL perché REW non sa che sta misurando una tensione: i valori assoluti non hanno significato, contano le differenze.

<p align="center">
  <img src="misure_rew/01_scheda_calibrazione.png" width="700"><br>
  <em>Loopback della scheda audio, senza il circuito: piatto entro pochi decimi di decibel da 20 Hz a 20 kHz.</em>
</p>

### Risposta in frequenza

Le curve dell'equalizzatore sono nette, cioè con il loopback sottratto. Con i tre comandi di tono al centro la catena è piatta, e il guadagno misurato è +20.5 dB contro i +20.4 dB della simulazione.

I picchi stretti a 50 Hz, 150 Hz e sulle armoniche successive sono ronzio di rete raccolto dalla breadboard. L'ho verificato: non viene dall'alimentatore né dalla catena di misura, che ho controllato separatamente, e mettendo a massa la carcassa del potenziometro dei bassi le armoniche del ronzio calano di 4.5 dB. Lo stesso ronzio peggiora THD+N e SNR, che sulla millefori dovrebbero essere migliori.

<p align="center">
  <img src="misure_rew/02_catena_piatta.png" width="700"><br>
  <em>Catena completa, bassi, medi e alti al centro.</em>
</p>

Le tre bande, ciascuna al massimo, al centro e al minimo, con gli altri comandi al centro:

<p align="center">
  <img src="misure_rew/03_eq_bassi.png" width="700"><br>
  <em>Bassi: ±11.7 dB.</em>
</p>

<p align="center">
  <img src="misure_rew/04_eq_medi.png" width="700"><br>
  <em>Medi: +12.3 dB a circa 510 Hz, −12.5 dB a circa 520 Hz.</em>
</p>

<p align="center">
  <img src="misure_rew/05_eq_alti.png" width="700"><br>
  <em>Alti: ±11 dB.</em>
</p>

### Distorsione

Sinusoide a 100 Hz. Il livello del generatore è in dBFS; l'ampiezza reale l'ho misurata con il Fluke su `Cin`: 0 dBFS corrispondono a 0.312 Vrms, cioè 0.441 Vpk. Le prime due righe sono il loopback, cioè il fondo della misura.

| | generatore | ampiezza su `Cin` | THD | 2ª | 3ª | THD+N | SNR | screenshot |
|---|---|---|---|---|---|---|---|---|
| loopback | −20 dBFS | | 0.0062 % | 0.00077 % | 0.0024 % | 0.11 % | 58.8 dB | [07](misure_rew/07_distorsione_loop_-20dBFS.png) |
| loopback | 0 dBFS | | 0.031 % | 0.00085 % | 0.030 % | 0.034 % | 76.7 dB | [08](misure_rew/08_distorsione_loop_0dBFS.png) |
| catena | −20 dBFS | 0.044 Vpk | 0.029 % | 0.028 % | 0.0026 % | 0.57 % | 44.9 dB | [09](misure_rew/09_distorsione_-20dBFS.png) |
| catena, ripetizione | −20 dBFS | 0.044 Vpk | 0.038 % | 0.037 % | 0.0031 % | 0.53 % | 45.5 dB | [09b](misure_rew/09b_distorsione_-20dBFS_ripetizione.png) |
| catena | −15 dBFS | 0.078 Vpk | 0.054 % | 0.053 % | 0.0038 % | 0.46 % | 46.8 dB | [10](misure_rew/10_distorsione_-15dBFS.png) |
| catena | −10 dBFS | 0.139 Vpk | 0.11 % | 0.11 % | 0.010 % | 0.32 % | 50.5 dB | [11](misure_rew/11_distorsione_-10dBFS.png) |
| catena | −5 dBFS | 0.248 Vpk | 0.16 % | 0.16 % | 0.021 % | 0.23 % | 55.2 dB | [12](misure_rew/12_distorsione_-5dBFS.png) |
| catena | 0 dBFS | 0.441 Vpk | 0.27 % | 0.26 % | 0.067 % | 0.30 % | 57.5 dB | [13](misure_rew/13_distorsione_0dBFS.png) |

La distorsione è quasi tutta seconda armonica, come previsto per lo stadio a JFET, e cresce con il livello. Le due misure a −20 dBFS differiscono di circa il 30 % sulla seconda armonica: a quel livello la THD+N è dominata dal rumore (0.57 % contro 0.029 % di THD) e la ripetibilità ne risente.

<p align="center">
  <img src="misure_rew/13_distorsione_0dBFS.png" width="700"><br>
  <em>Spettro a 0 dBFS: seconda armonica a 200 Hz e terza a 300 Hz.</em>
</p>

### Confronto con la simulazione

Le ampiezze su `Cin` sono esattamente i valori di `vamp` della `.four` nella simulazione del 6/11, quindi misura e simulazione si confrontano livello per livello:

| ampiezza su `Cin` | H2 formula A/(4·Vov·F²) | H2 simulata | H2 misurata | misura ÷ simulazione | H3 simulata | H3 misurata |
|---|---|---|---|---|---|---|
| 0.044 Vpk | 0.050 % | 0.047 % | 0.028–0.037 % | 0.60–0.79 | 0.0002 % | 0.0026–0.0031 % |
| 0.078 Vpk | 0.088 % | 0.083 % | 0.053 % | 0.64 | 0.0007 % | 0.0038 % |
| 0.139 Vpk | 0.157 % | 0.148 % | 0.11 % | 0.75 | 0.0022 % | 0.010 % |
| 0.248 Vpk | 0.28 % | 0.264 % | 0.16 % | 0.61 | 0.0069 % | 0.021 % |
| 0.441 Vpk | 0.50 % | 0.473 % | 0.26 % | 0.55 | 0.022 % | 0.067 % |

La formula usa Vov = 0.73 V e F = 5.4.

La seconda armonica misurata è fra 0.55 e 0.79 volte quella simulata. Non credo sia un errore di banco. Il guadagno misurato coincide con quello simulato, quindi la pendenza ($g_m$) del J201 nel punto di lavoro è quella del modello; la H2 però dipende dalla curvatura della caratteristica, e il modello del pezzo 6 l'ho ricavato da due soli punti (IDSS e un punto su 2.2 kΩ), cioè imponendo la legge quadratica.

Due punti di lavoro misurati in circuiti diversi stanno sopra quella parabola: a 9 V $V_{gs}$ = −0.088 V con $I_d$ = 0.491 mA (misurata sia su `Rs` sia su `Rd`), a 18 V $V_{gs}$ = −0.077 V con $I_d$ = 0.507 mA. Facendo passare $I_d = I_{DSS}(1 - V_{gs}/V_p)^n$ per IDSS, per il punto della caratterizzazione e per ciascuno dei due punti di lavoro, l'esponente viene n ≈ 1.61 e n ≈ 1.52 invece di 2. Con la formula $H_2/H_1 = (n-1)\,A/(4X)$ del README principale, un esponente fra 1.5 e 1.7 dà una H2 pari a 0.62–0.79 volte quella quadratica, che è proprio lo scarto misurato.

Ci sono due conferme indipendenti. La validazione del blocco 1 a 9 V aveva lo stesso rapporto: 0.25 % misurato contro 0.35 % previsto, cioè 0.71. E la correlazione sui 22 esemplari, IDSS ∝ |Vp|^1.59, ha anch'essa un esponente vicino a 1.6 invece di 2. Sembra quindi una proprietà dell'esemplare e non della misura. Per confermarlo serve una curva $I_d$–$V_{gs}$ completa del pezzo 6, con 6–7 resistenze di source diverse.

La terza armonica misurata è più alta di quella simulata soprattutto ai livelli bassi, dove pesano la scheda audio (0.0024–0.030 % in loopback) e il rumore.

### Legge del volume

Il 6/11 ho misurato in REW anche la legge del potenziometro di volume sulla catena completa. Le curve non le ho salvate, i numeri sì; sono letti dal grafico di REW, e le curve sono da rifare sulla millefori. La pista misura 99.5 kΩ.

| resistenza fra cursore e linguetta 1 | attenuazione misurata | prevista |
|---|---|---|
| 99.2 kΩ (massimo) | ≈ 0 dB | 0 dB |
| 51.1 kΩ | −6.0 dB | −5.8 dB |
| 18.04 kΩ | −15.0 dB | −14.8 dB |
| 9.36 kΩ | −21.7 dB | −20.5 dB |

---

## Verifica in simulazione

Ho verificato il blocco prima con un risolutore ad analisi nodale scritto apposta, poi rileggendo il file `.cir` con un parser indipendente. Il `.cir` è rimasto alla versione iniziale, con `RF` = 100 kΩ e senza `Ccomp`, e usa operazionali ideali: va bene per la risposta dell'equalizzatore, ma rumore, slew rate, margine di modo comune e stabilità vanno controllati con il modello del TL072, nelle simulazioni della catena completa.

La simulazione del 6/11/2026 riproduce la catena della breadboard (alimentazione a 17.88 V, esemplare `k=3`, comandi di tono al centro, volume al massimo) e contiene un'analisi `.four` a 100 Hz sull'uscita, `V(dsp)`. La THD riportata nel log è:

| ampiezza d'ingresso `vamp` | THD |
|---|---|
| 0.044 | 0.046664 % |
| 0.078 | 0.082745 % |
| 0.139 | 0.147579 % |
| 0.248 | 0.264008 % |
| 0.441 | 0.473445 % |

Per la `.four` va usato `N-Period=5`, non `-1`.

La simulazione della versione attuale, con `RF` 68 kΩ, `Cout3` 22 µF, `Ra`/`Rb` e la Daisy rappresentata da `Rload3` = 30 kΩ, è `finale_2026-12-08.asc`. I numeri di distorsione qui sopra vengono dalla versione del 6/11: cambiare `RF` non cambia la H2, perché gli operazionali lavorano in zona lineare.

---

## File

| | |
|---|---|
| `Blocco3_EQ.cir` | netlist del solo blocco 3 con operazionali ideali; si apre direttamente in LTspice (`File → Open`, tipo *All Files*). I comandi `b`, `m`, `t` vanno da 0 (attenuazione) a 1 (esaltazione); a 0.5 la risposta è piatta. Le righe `.step` vanno scommentate una alla volta |
| `finale.asc` | catena completa, blocchi 1, 2 e 3 a 17.4 V con valori nominali; `.op` e `.ac` con `.step` sui comandi |
| `finale_2026-11-06.asc` | catena della breadboard come misurata: valori misurati dei componenti, pezzo 6, 18 V, `Ccomp` 220 pF su `RM2`, `RF` 100 kΩ, `Cout3` 1 µF, `Rterm`, senza partitore; `.tran` e `.four` con `.step` sull'ampiezza d'ingresso. Da qui vengono i numeri della distorsione |
| `finale_2026-12-08.asc` | versione per la millefori: come la precedente, ma con `RF` 68 kΩ, `Cout3` 22 µF bipolare, `Ra` 4.7 kΩ, `Rb` 1.2 kΩ, `Rload3` 30 kΩ (la Daisy), senza `Rterm`; `.four 100 9 5 V(dsp)` |
| `finale_2026-11-06.log` | risultati della simulazione del 6/11, THD compresa |
| `circuito_completo.jpg` | foto della catena completa montata sulla breadboard |
| `misure_rew/` | screenshot di REW: loopback, risposta in frequenza e bande dell'equalizzatore (2/11/2026), distorsione (6/11/2026) |
| `COMPONENTI.md` | distinta del blocco 3 e dell'alimentazione a 18 V, scritta prima dell'ordine |

---

## Prossimo passo

Il preamp passa dalla breadboard a una millefori unica (stripboard 100×160 mm, 39 strisce da 62 fori) con i blocchi 1, 2 e 3 e l'uscita verso la Daisy. La breadboard ha dato problemi soprattutto per i contatti volanti, quindi il montaggio e il collaudo si fanno un blocco alla volta: prima l'alimentazione, poi il blocco 1, il volume, bassi e alti, medi e giratore, e per ultimi recupero e uscita. I potenziometri restano fuori dalla scheda, collegati con fili.

Valori attesi in continua sul blocco 3: uscite di tutti gli operazionali a circa 8.9 V, come VMID; dopo `Cout3` (nodi `C3` e `DSP`) circa 0 V.
