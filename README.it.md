<div align="center">

[English](README.md) · **Italiano**

# 🏠 Planim-inator

**L'editor di planimetrie che sta tutto in un file.**

Disegna muri e stanze, arreda la casa con oltre 40 oggetti in scala reale ed esporta il risultato in PNG o SVG.<br>
Funziona nel browser, anche offline, senza installare niente e senza creare account.

[![Licenza: MIT](https://img.shields.io/badge/licenza-MIT-blue.svg)](LICENSE)
![Un solo file HTML](https://img.shields.io/badge/file-1%20HTML-orange.svg)
![Zero dipendenze](https://img.shields.io/badge/dipendenze-0-brightgreen.svg)
![Funziona offline](https://img.shields.io/badge/funziona-offline-brightgreen.svg)
![Lingue: italiano e inglese](https://img.shields.io/badge/lingue-italiano%20%7C%20english-informational.svg)

### [▶ Provalo online](https://francescofdd5.github.io/Planim-inator/?lang=it)

[Scarica `index.html`](https://github.com/FrancescoFdd5/Planim-inator/raw/main/index.html) · [Guida all'uso](#guida-alluso) · [Scorciatoie](#scorciatoie-da-tastiera-e-mouse)

![Planim-inator con la planimetria di esempio](docs/screenshot-chiaro.png)

</div>

---

## Indice

- [Perché Planim-inator](#perché-planim-inator)
- [Avvio rapido](#avvio-rapido)
- [Funzionalità](#funzionalità)
- [Guida all'uso](#guida-alluso)
  - [L'interfaccia](#linterfaccia)
  - [Lingua](#lingua)
  - [Unità di misura e coordinate](#unità-di-misura-e-coordinate)
  - [Disegnare i muri](#disegnare-i-muri)
  - [Creare le stanze](#creare-le-stanze)
  - [Modificare le stanze](#modificare-le-stanze)
  - [Inserire e modificare gli oggetti](#inserire-e-modificare-gli-oggetti)
  - [Porte e finestre](#porte-e-finestre)
  - [Quote](#quote)
  - [Testi](#testi)
  - [Etichette](#etichette)
  - [Selezione multipla, allineamento e ordine](#selezione-multipla-allineamento-e-ordine)
  - [Livelli e visibilità](#livelli-e-visibilità)
  - [Griglia e aggancio](#griglia-e-aggancio)
  - [Temi](#temi)
- [Libreria degli oggetti](#libreria-degli-oggetti)
- [Salvare, aprire e ripristinare](#salvare-aprire-e-ripristinare)
- [Esportare in PNG e SVG](#esportare-in-png-e-svg)
- [Scorciatoie da tastiera e mouse](#scorciatoie-da-tastiera-e-mouse)
- [Domande frequenti](#domande-frequenti)
- [Formato del file di progetto](#formato-del-file-di-progetto)
- [Compatibilità](#compatibilità)
- [Privacy](#privacy)
- [Limiti noti](#limiti-noti)
- [Per sviluppatori](#per-sviluppatori)
- [Contribuire](#contribuire)
- [Licenza](#licenza)
- [Autore](#autore)

---

## Perché Planim-inator

- **Un solo file.** Tutto l'editor (interfaccia, grafica e logica) sta in [`index.html`](index.html): lo copi su una chiavetta, lo mandi per email o lo apri da qualsiasi cartella.
- **Nessuna dipendenza.** Niente framework, niente librerie esterne, niente fase di compilazione: HTML, CSS e JavaScript puro.
- **Offline e privato.** L'editor non fa richieste di rete. I tuoi progetti restano sul tuo computer.
- **Misure vere.** Si lavora in centimetri, le superfici sono calcolate in m² e gli oggetti della libreria hanno le dimensioni tipiche dei mobili reali.
- **In italiano e in inglese.** Interfaccia, nomi degli oggetti e formati numerici (virgola decimale in italiano, punto in inglese) seguono la lingua scelta, che puoi cambiare in qualsiasi momento.

---

## Avvio rapido

### Provalo online

Apri **<https://francescofdd5.github.io/Planim-inator/>**: l'editor parte subito nel browser, senza installare niente. Anche nella versione online i progetti restano sul tuo dispositivo.

La lingua viene scelta in base a quella del browser. Per aprirlo direttamente in italiano usa [`?lang=it`](https://francescofdd5.github.io/Planim-inator/?lang=it).

### Usarlo sul tuo computer

1. Scarica [`index.html`](https://github.com/FrancescoFdd5/Planim-inator/raw/main/index.html) (oppure clona il repository).
2. Aprilo con doppio clic: si apre nel browser predefinito.
3. Al primo avvio trovi una planimetria di esempio. Premi **Nuovo** per partire da un foglio bianco.

```bash
git clone https://github.com/FrancescoFdd5/Planim-inator.git
cd Planim-inator
# poi apri index.html nel browser
```

### Pubblicarlo online con GitHub Pages

1. Fai un fork del repository (o usa il tuo).
2. Vai in **Settings → Pages**.
3. In **Build and deployment** scegli **Deploy from a branch**, branch `main`, cartella `/ (root)`, e salva.
4. Dopo un minuto l'editor è raggiungibile all'indirizzo `https://<tuo-utente>.github.io/Planim-inator/`.

### Ospitarlo su un altro server

È una pagina statica: basta copiare `index.html` su qualsiasi server web. Per provarlo in locale con un server:

```bash
python -m http.server 8000
# poi apri http://localhost:8000
```

---

## Funzionalità

**Disegno**
- Muri con spessore regolabile e **giunzioni automatiche negli angoli**.
- Stanze **rettangolari** (trascinando) o **poligonali** (vertice per vertice).
- **Rileva stanze**: ricava in automatico i pavimenti da tutti i perimetri chiusi dai muri.
- **Quote** con la misura in metri e **testi** liberi, ruotabili e colorabili.
- Vincolo degli angoli a 0° / 45° / 90° con `Shift`.

**Arredamento**
- **44 oggetti** in 7 categorie, disegnati in pianta e in scala reale.
- Porte e finestre che **si agganciano al muro** prendendone inclinazione e spessore.
- Ridimensionamento, rotazione libera o a scatti di 15°, specchiatura, colori e opacità per ogni oggetto.

**Misure**
- Superficie di ogni stanza in m² e **superficie totale** del progetto.
- Ingombro (larghezza × altezza) di ogni stanza.
- Lunghezza dei muri mostrata mentre li disegni e li modifichi.

**Organizzazione**
- **Livelli**: mostra o nascondi stanze, muri, oggetti, quote, testi ed etichette, anche per categoria di oggetti.
- **Cinque temi grafici**: Chiaro, Caldo, Minimal, Blueprint e Notte.
- **Due lingue**: italiano e inglese, con un selettore nella barra in alto.
- Selezione multipla, allineamento, ordine di sovrapposizione, copia, incolla e duplica.
- **Annulla / Ripeti** fino a 90 passaggi.

**File**
- Salvataggio del progetto in un file `.json` e riapertura.
- **Ripristino automatico** dell'ultimo lavoro alla riapertura della pagina.
- **Esportazione** in PNG (da 1× a 4×) o SVG vettoriale, con sfondo a scelta, margine e griglia opzionale.

<div align="center">

![Lo stesso progetto con il tema Blueprint](docs/screenshot-blueprint.png)

*Lo stesso progetto con il tema Blueprint.*

</div>

---

## Guida all'uso

### L'interfaccia

| Zona | Cosa contiene |
|---|---|
| **Barra in alto** | Strumenti di disegno, Annulla/Ripeti, griglia e aggancio, tema, **Rileva stanze**, zoom, i comandi **Nuovo**, **Esempio**, salva 💾, apri 📂, **Esporta**, il selettore della lingua **IT / EN** e la guida **?** |
| **Pannello sinistro** | Scheda **Libreria** (gli oggetti da inserire) e scheda **Livelli** (visibilità ed elenco delle stanze) |
| **Area di disegno** | La planimetria, con la griglia |
| **Pannello destro** | Le proprietà dell'elemento selezionato. Senza selezione mostra il riepilogo del progetto: nome, numero di stanze, superficie totale, muri, oggetti e colori del tema |
| **Barra di stato** (in basso a sinistra) | Livello di zoom, posizione del puntatore in cm e un suggerimento sullo strumento attivo |

Per muoverti nel disegno:
- **Zoom:** rotellina del mouse (zooma verso il puntatore), pulsanti **−** e **+**, oppure i tasti `+` e `-`. Va dal 4% al 1000%.
- **Adatta alla finestra:** pulsante **Adatta** o tasto `F`.
- **Panoramica:** tieni premuta la `barra spaziatrice` e trascina, oppure trascina con il tasto centrale o destro del mouse, oppure usa lo strumento ✋ (`H`).

### Lingua

Planim-inator parla **italiano** e **inglese**.

- **Al primo avvio** la lingua segue quella del browser: italiano se il browser è in italiano, inglese in tutti gli altri casi.
- **Per cambiarla** usa il selettore **IT / EN** nella barra in alto, accanto a **?**. La scelta viene ricordata dal browser.
- **Da un link:** aggiungi `?lang=it` o `?lang=en` all'indirizzo della pagina per aprirla in una lingua precisa.

Cambiando lingua si traducono anche i **nomi predefiniti** già presenti nel disegno: i nomi degli oggetti della libreria, le stanze "Stanza 1", "Stanza 2"… e i testi della planimetria di esempio. I nomi che hai scritto tu restano come sono. Lo stesso vale quando apri un progetto creato nell'altra lingua.

### Unità di misura e coordinate

- Tutte le misure interne sono in **centimetri**: 1 unità = 1 cm.
- Le lunghezze vengono mostrate in metri con due decimali (`3,85 m`), le superfici in m² con un decimale (`16,7 m²`). In inglese il separatore decimale è il punto (`3.85 m`).
- L'asse **X** cresce verso destra e l'asse **Y** cresce **verso il basso**.
- Gli angoli sono in gradi e crescono in senso orario.

### Disegnare i muri

1. Scegli lo strumento **Muro** (`W`).
2. Clicca il punto di partenza, poi clicca ogni angolo: ogni clic crea subito un segmento di muro.
3. Termina con `Invio`, doppio clic o `Esc`.

Mentre disegni:
- viene mostrata la lunghezza del segmento in corso;
- `Shift` vincola la direzione a multipli di 45°;
- il puntatore **si aggancia** agli estremi dei muri e ai vertici delle stanze vicini (entro 12 pixel sullo schermo), altrimenti alla griglia;
- `Alt` disattiva temporaneamente ogni aggancio.

Quando due muri condividono un estremo, Planim-inator li prolunga di mezzo spessore per chiudere l'angolo in modo pulito.

**Modificare un muro.** Selezionalo e trascina i cerchietti alle estremità per allungarlo o ruotarlo (`Shift` vincola l'angolo). Nel pannello a destra puoi impostare con precisione coordinate di inizio e fine, **lunghezza**, **angolo**, **spessore** e **colore**. I muri nuovi nascono con 10 cm di spessore.

### Creare le stanze

Le stanze sono i pavimenti colorati, con nome e superficie. Ci sono tre modi per crearle:

| Metodo | Come |
|---|---|
| **Rettangolare** (`E`, pulsante **Rett.**) | Trascina da un angolo all'angolo opposto, oppure fai due clic. Mentre trascini vedi le misure. |
| **Poligonale** (`R`, pulsante **Stanza**) | Clicca ogni vertice. Chiudi cliccando sul primo punto, con `Invio` o con doppio clic. `Shift` vincola gli angoli. Servono almeno 3 vertici. |
| **Rileva stanze** (pulsante **⌂ Rileva stanze**) | Cerca tutti i perimetri chiusi dai muri e crea una stanza per ciascuno, già rientrata di mezzo spessore di muro. Non duplica le stanze che esistono già e ignora gli spazi più piccoli di 0,08 m². |

Le stanze nuove si chiamano "Stanza 1", "Stanza 2" e così via: rinominale dal pannello a destra.

> **Suggerimento.** Perché **Rileva stanze** funzioni, i muri devono toccarsi davvero. Disegnali con l'aggancio attivo: gli estremi si attaccano da soli a quelli vicini.

### Modificare le stanze

Seleziona una stanza per vedere nel pannello destro **superficie**, **ingombro** e **numero di vertici**, e per modificarla:

- **Spostare un vertice:** trascina un cerchietto. Con `Shift` il lato resta allineato a 0° / 45° / 90° rispetto al vertice precedente.
- **Aggiungere un vertice:** doppio clic su un lato.
- **Eliminare un vertice:** `Alt` + clic sul vertice (la stanza deve restare con almeno 3 vertici).
- **Scalare tutta la stanza:** trascina i quadratini viola agli angoli del suo ingombro. Con `Shift` la scala è uniforme.
- **Aggiorna dai muri:** ricalcola la forma della stanza dal perimetro di muri che la racchiude.
- **Rendi rettangolare:** sostituisce la forma con il suo rettangolo d'ingombro.

**Riempimento.** Ogni stanza ha tre modalità di colore:

| Modalità | Effetto |
|---|---|
| **Colore del tema** | Usa il colore delle stanze del tema attivo. |
| **Legato ai muri** | Prende il colore del muro che delimita la stanza per la lunghezza maggiore e lo schiarisce verso lo sfondo. Se colori i muri, i pavimenti li seguono. È la modalità delle stanze create con **Rileva stanze**. |
| **Personalizzato** | Un colore scelto da te. |

Puoi anche regolare l'**opacità**, aggiungere un **bordo** (spessore e colore) e gestire l'etichetta (vedi [Etichette](#etichette)).

### Inserire e modificare gli oggetti

1. Nella scheda **Libreria** clicca un oggetto: l'anteprima segue il puntatore.
2. Clicca sulla planimetria per posarlo. Se l'aggancio è attivo, si allinea alla griglia.

Con un oggetto selezionato:
- **Spostare:** trascinalo. Con `Shift` il movimento resta orizzontale o verticale.
- **Ridimensionare:** trascina i quadratini agli angoli o sui lati; il lato opposto resta fermo. Con `Shift` sugli angoli mantieni le proporzioni. Sugli oggetti molto sottili le maniglie dei lati si nascondono, così puoi trascinarli comodamente.
- **Ruotare:** trascina il cerchietto arancione sopra l'oggetto. Con `Shift` ruoti a scatti di 15°. I pulsanti ↺ ↻ ruotano di 90°.
- **Specchiare:** pulsanti ↔ (orizzontale) e ↕ (verticale).

Nel pannello destro puoi anche impostare **nome**, **categoria**, posizione, **larghezza**, **profondità**, **rotazione**, **raggio degli angoli**, colore di **riempimento** e **bordo**, **spessore del bordo** e **opacità**. Il pulsante **T** accanto a un colore torna al colore del tema.

### Porte e finestre

Porte, porte doppie, porte scorrevoli, finestre e portafinestre **si agganciano da sole al muro più vicino** (entro 45 cm) quando le posi o le trascini: si allineano al muro, ne prendono lo spessore e un cerchietto arancione mostra il punto di aggancio. Se sposti il muro dopo, usa **Aggancia al muro** 🧲 nel pannello per riagganciarle.

L'arco di apertura delle porte è disegnato sul lato "fronte" dell'oggetto: usa la specchiatura ↔ ↕ o la rotazione per scegliere verso e lato di apertura.

### Quote

1. Scegli lo strumento **Quota** (`Q`).
2. Trascina dal punto iniziale al punto finale, oppure fai due clic. `Shift` vincola l'angolo.

La quota mostra la distanza in metri. Selezionata, ha due cerchietti per spostare gli estremi (con aggancio) e un quadratino arancione per allontanare la linea dall'oggetto misurato. Nel pannello regoli coordinate, **distanza della linea**, **dimensione del testo** e **colore**.

### Testi

1. Scegli lo strumento **Testo** (`T`) e clicca dove vuoi scrivere.
2. Inserisci il testo nella finestra che si apre.

Doppio clic su un testo per modificarlo. Nel pannello puoi cambiare contenuto, posizione, **dimensione**, **rotazione**, **grassetto**, **colore** e **allineamento** (sinistra, centro, destra).

### Etichette

- Ogni **stanza** mostra il nome, la superficie e, se lo attivi nei Livelli, l'ingombro. Puoi nascondere il nome, cambiare dimensione e colore del testo e spostare l'etichetta.
- Ogni **oggetto** può mostrare il suo nome sotto di sé, con dimensione, colore e posizione regolabili.
- **Trascina le etichette direttamente sulla planimetria** per spostarle. **Ripristina posizione** le riporta al punto predefinito.

### Selezione multipla, allineamento e ordine

- `Shift` + clic aggiunge o toglie un elemento dalla selezione.
- Trascina su uno spazio vuoto per selezionare con un rettangolo (con `Shift` aggiungi alla selezione).
- `Ctrl+A` seleziona tutto, esclusi gli oggetti delle categorie nascoste.

Con più elementi selezionati il pannello applica le modifiche a tutti quelli compatibili: riempimento, bordo, raggio, rotazione, spessore e colore dei muri. Puoi **allinearli** a sinistra, al centro o a destra, in alto, al centro o in basso.

Per ogni selezione trovi anche:
- **Ordine:** porta in primo piano ⤒ o in fondo ⤓ rispetto agli elementi dello stesso tipo.
- **Azioni:** duplica ⧉ ed elimina 🗑.

I tipi di elemento si sovrappongono sempre in quest'ordine, dal basso verso l'alto: stanze, muri, porte e finestre, oggetti, quote, etichette, testi.

### Livelli e visibilità

La scheda **Livelli** contiene:

- **Visibilità generale:** stanze, muri, oggetti, quote, testi.
- **Etichette:** nomi delle stanze, superficie (m²), ingombro (L × H), nomi degli oggetti.
- **Categorie di oggetti:** per ogni categoria puoi nascondere gli oggetti 👁 o solo i loro nomi **A**. Accanto al nome vedi quanti oggetti contiene. All'inizio i nomi di **Porte e finestre** e **Forme generiche** sono nascosti.
- **Elenco stanze:** clicca un nome per selezionare la stanza; accanto c'è la sua superficie.

Gli oggetti nascosti non vengono selezionati dal rettangolo di selezione né da `Ctrl+A`, e per impostazione predefinita restano fuori dall'esportazione.

### Griglia e aggancio

- **Passo della griglia:** 5, 10, 20, 25 o 50 cm. Ogni 10 passi c'è una linea più marcata.
- **🧲 Aggancio** (`S`): punti, spostamenti e ridimensionamenti procedono a multipli del passo.
- **▦ Griglia** (`G`): mostra o nasconde la griglia.
- **Magnete:** indipendentemente dalla griglia, i punti si attaccano agli estremi dei muri e ai vertici delle stanze vicini.
- `Alt` durante il trascinamento disattiva ogni aggancio per un posizionamento libero.
- Le **frecce** spostano la selezione di un passo di griglia; con `Shift` di cinque passi.

### Temi

| Tema | Stile |
|---|---|
| **Chiaro** | Sfondo bianco, muri antracite, pavimenti color avorio. È il tema predefinito. |
| **Caldo** | Toni crema e legno. |
| **Minimal** | Bianco e nero, essenziale. |
| **Blueprint** | Il classico disegno tecnico: fondo blu e linee chiare. |
| **Notte** | Tema scuro, riposante per gli occhi. |

Il tema decide i colori di sfondo, griglia, muri, stanze, oggetti, testi e quote. Gli elementi a cui hai dato un colore personalizzato lo mantengono anche se cambi tema.

---

## Libreria degli oggetti

Dimensioni predefinite in centimetri (larghezza × profondità). Dopo averli posati puoi ridimensionarli liberamente.

<details>
<summary><b>Porte e finestre</b> (5 oggetti)</summary>

| Oggetto | Misure |
|---|---|
| Porta | 85 × 10 |
| Porta doppia | 140 × 10 |
| Porta scorrevole | 90 × 10 |
| Finestra | 120 × 30 |
| Portafinestra | 160 × 30 |

</details>

<details>
<summary><b>Soggiorno</b> (8 oggetti)</summary>

| Oggetto | Misure |
|---|---|
| Divano 3 posti | 220 × 90 |
| Divano 2 posti | 160 × 90 |
| Poltrona | 85 × 85 |
| Tavolino | 110 × 60 |
| Mobile TV | 180 × 45 |
| Libreria | 180 × 35 |
| Tappeto | 240 × 160 |
| Pianta | 50 × 50 |

</details>

<details>
<summary><b>Cucina</b> (9 oggetti)</summary>

| Oggetto | Misure |
|---|---|
| Tavolo | 160 × 90 |
| Tavolo tondo | 120 × 120 |
| Sedia | 45 × 45 |
| Cucina lineare | 260 × 60 |
| Lavello | 60 × 50 |
| Piano cottura | 60 × 60 |
| Frigorifero | 70 × 70 |
| Forno | 60 × 60 |
| Lavastoviglie | 60 × 60 |

</details>

<details>
<summary><b>Camera da letto</b> (7 oggetti)</summary>

| Oggetto | Misure |
|---|---|
| Letto matrimoniale | 160 × 200 |
| Letto singolo | 90 × 200 |
| Comodino | 45 × 40 |
| Armadio | 250 × 60 |
| Scrivania | 130 × 60 |
| Cassettiera | 100 × 45 |
| Culla | 120 × 65 |

</details>

<details>
<summary><b>Bagno</b> (6 oggetti)</summary>

| Oggetto | Misure |
|---|---|
| WC | 40 × 62 |
| Bidet | 38 × 55 |
| Lavabo | 65 × 48 |
| Doccia | 90 × 90 |
| Vasca | 170 × 75 |
| Lavatrice | 60 × 60 |

</details>

<details>
<summary><b>Esterno e scale</b> (4 oggetti)</summary>

| Oggetto | Misure |
|---|---|
| Scala | 110 × 280 |
| Balcone | 300 × 120 |
| Auto | 180 × 430 |
| Albero | 150 × 150 |

</details>

<details>
<summary><b>Forme generiche</b> (5 oggetti)</summary>

| Oggetto | Misure |
|---|---|
| Rettangolo | 100 × 60 |
| Cerchio | 80 × 80 |
| Forma a L | 120 × 100 |
| Triangolo | 100 × 90 |
| Freccia | 120 × 40 |

</details>

---

## Salvare, aprire e ripristinare

| Azione | Come | Risultato |
|---|---|---|
| **Salva** | 💾 o `Ctrl+S` | Scarica il progetto come `nome-progetto-AAAAMMGG-HHMM.json` |
| **Apri** | 📂 | Carica un file `.json` salvato in precedenza |
| **Nuovo** | pulsante **Nuovo** | Svuota il foglio (chiede conferma) |
| **Esempio** | pulsante **Esempio** | Carica l'appartamento di esempio (chiede conferma) |

**Ripristino automatico.** A ogni modifica il progetto viene salvato nella memoria locale del browser (`localStorage`). Quando riapri la pagina ritrovi l'ultimo lavoro e compare il messaggio "Progetto precedente ripristinato".

> **Attenzione.** La memoria locale tiene **un solo progetto** per browser ed è legata all'indirizzo della pagina: il file aperto dal disco e la versione su GitHub Pages hanno memorie separate. Se cancelli i dati di navigazione, il progetto si perde. Per i lavori importanti usa sempre **Salva**.

Il nome del progetto si cambia nel pannello destro quando non è selezionato niente, e viene usato per i nomi dei file salvati ed esportati.

---

## Esportare in PNG e SVG

Premi **⤓ Esporta** o `Ctrl+E`. Le opzioni sono:

| Opzione | Valori |
|---|---|
| **Formato** | PNG (immagine) o SVG (vettoriale, scalabile senza perdita di qualità) |
| **Risoluzione PNG** | 1× (1 pixel = 1 cm), 2× (predefinita), 3×, 4× |
| **Sfondo** | Colore del tema, bianco o trasparente |
| **Margine** | Spazio attorno al disegno, in cm (predefinito 40) |
| **Includi la griglia** | Aggiunge la griglia all'immagine |
| **Solo elementi visibili** | Rispetta le impostazioni dei Livelli (attiva di default). Se la disattivi, esporta tutto. |

La finestra mostra in anticipo la dimensione dell'area esportata e del PNG risultante. Per esempio, l'appartamento di esempio (10 × 8 m, più titolo e quote) con 40 cm di margine occupa circa 11,7 × 10,7 m e diventa un PNG di circa 1165 × 1065 pixel a 1× e 2330 × 2130 pixel a 2×. L'altezza esatta dipende un po' dal carattere con cui il browser disegna il titolo.

Le maniglie di selezione non finiscono mai nell'esportazione. Il PNG ha un limite di 80 milioni di pixel: per planimetrie molto grandi riduci la risoluzione o usa l'SVG.

**Per stampare** esporta in PNG a 3× o 4× (oppure in SVG) e stampa l'immagine.

---

## Scorciatoie da tastiera e mouse

Su Mac usa `Cmd` al posto di `Ctrl`.

### Strumenti

| Tasto | Strumento |
|---|---|
| `V` | Seleziona / sposta |
| `W` | Muro |
| `R` | Stanza poligonale |
| `E` | Stanza rettangolare |
| `Q` | Quota |
| `T` | Testo |
| `H` | Panoramica |

### Comandi

| Tasto | Azione |
|---|---|
| `Ctrl+Z` | Annulla |
| `Ctrl+Y` o `Ctrl+Shift+Z` | Ripeti |
| `Ctrl+C` / `Ctrl+V` | Copia / Incolla |
| `Ctrl+D` | Duplica |
| `Ctrl+A` | Seleziona tutto |
| `Ctrl+S` | Salva il progetto |
| `Ctrl+E` | Esporta |
| `Canc` o `Backspace` | Elimina la selezione |
| `Esc` | Annulla il disegno in corso, deseleziona e chiude le finestre |
| `Invio` | Termina il muro o la stanza in corso |
| Frecce | Sposta di un passo di griglia (`Shift` = 5 passi) |
| `F` | Adatta alla finestra |
| `G` | Mostra / nasconde la griglia |
| `S` | Attiva / disattiva l'aggancio |
| `+` / `-` | Zoom avanti / indietro |

### Mouse

| Gesto | Azione |
|---|---|
| Rotellina | Zoom verso il puntatore |
| `Spazio` + trascina, tasto centrale o destro | Panoramica |
| `Shift` + clic | Aggiunge o toglie dalla selezione |
| Trascina su uno spazio vuoto | Selezione con rettangolo |
| Doppio clic su un lato di stanza | Aggiunge un vertice |
| `Alt` + clic su un vertice di stanza | Elimina il vertice |
| Doppio clic su un testo | Modifica il testo |
| `Shift` mentre disegni | Vincola a 0° / 45° / 90° |
| `Shift` mentre ruoti | Scatti di 15° |
| `Shift` su una maniglia d'angolo | Mantiene le proporzioni |
| `Alt` mentre trascini | Disattiva l'aggancio |

---

## Domande frequenti

<details>
<summary><b>Dove finiscono i miei dati?</b></summary>

Da nessuna parte: restano sul tuo computer. L'editor non fa richieste di rete. Il ripristino automatico usa la memoria locale del browser e i file vengono creati solo quando premi **Salva** o **Esporta**.
</details>

<details>
<summary><b>Funziona senza connessione?</b></summary>

Sì. Una volta scaricato `index.html`, puoi usarlo completamente offline.
</details>

<details>
<summary><b>"Rileva stanze" dice che non trova stanze chiuse. Perché?</b></summary>

I muri devono formare un perimetro davvero chiuso: gli estremi devono coincidere oppure un muro deve finire su un altro. Anche uno spazio di un paio di centimetri basta a lasciare la stanza "aperta". Ridisegna gli angoli con l'aggancio attivo (senza `Alt`), oppure trascina gli estremi dei muri finché non si attaccano.
</details>

<details>
<summary><b>Come cambio lo spessore dei muri?</b></summary>

Seleziona il muro e modifica **Spessore** nel pannello destro. Per cambiarne tanti insieme, selezionali tutti (`Shift` + clic o rettangolo di selezione) e imposta **Spessore muro**.
</details>

<details>
<summary><b>Posso usare il progetto su un altro computer?</b></summary>

Sì: salvalo con 💾, copia il file `.json` e aprilo con 📂 sull'altro computer.
</details>

<details>
<summary><b>Ho chiuso la pagina senza salvare. Ho perso tutto?</b></summary>

Probabilmente no: riapri la pagina **nello stesso browser e dallo stesso indirizzo** e il progetto viene ripristinato in automatico. Non funziona se hai cancellato i dati di navigazione o se usi una finestra in incognito.
</details>

<details>
<summary><b>Come faccio a stampare la planimetria?</b></summary>

Esporta in PNG ad alta risoluzione (3× o 4×) o in SVG, poi stampa l'immagine con il programma che preferisci.
</details>

<details>
<summary><b>L'editor si è aperto in inglese. Come lo metto in italiano?</b></summary>

Scegli **IT** nel selettore della lingua in alto a destra, accanto a **?**. Il browser ricorda la scelta. In alternativa apri la pagina con `?lang=it` in fondo all'indirizzo.
</details>

<details>
<summary><b>Posso aprire in inglese un progetto fatto in italiano?</b></summary>

Sì: il formato del file è lo stesso nelle due lingue. Quando lo apri, i nomi predefiniti (oggetti, "Stanza 1"…) passano alla lingua attiva; quelli che hai scritto tu restano invariati.
</details>

---

## Formato del file di progetto

I progetti salvati sono file JSON leggibili e modificabili anche a mano. Tutte le misure sono in centimetri.

```json
{
  "v": 1,
  "name": "Appartamento — piano terra",
  "theme": "chiaro",
  "grid": { "size": 10, "snap": true, "show": true },
  "show": { "rooms": true, "walls": true, "items": true, "roomNames": true, "areas": true,
            "roomSize": false, "itemNames": true, "dims": true, "texts": true },
  "catShow": { "soggiorno": true, "cucina": true },
  "catName": { "aperture": false, "soggiorno": true },
  "walls": [ { "id": "wabc1234", "type": "wall", "x1": 0, "y1": 0, "x2": 1000, "y2": 0, "thickness": 30 } ],
  "rooms": [ { "id": "rabc1234", "type": "room", "name": "Soggiorno",
               "points": [[15, 15], [395, 15], [395, 455], [15, 455]],
               "fillMode": "wall", "opacity": 1, "fill": null, "stroke": "none", "strokeW": 0,
               "lx": 0, "ly": 0, "labelSize": 22 } ],
  "items": [ { "id": "iabc1234", "type": "item", "kind": "sofa3", "cat": "soggiorno", "name": "Divano 3 posti",
               "x": 95, "y": 355, "w": 220, "h": 90, "rot": 180,
               "fill": null, "stroke": null, "strokeW": 2, "radius": 2,
               "showLabel": true, "lx": null, "ly": null, "labelSize": 12 } ],
  "dims":  [ { "id": "dabc1234", "type": "dim", "x1": 0, "y1": 0, "x2": 1000, "y2": 0, "off": -70, "size": 20, "sw": 1.4 } ],
  "texts": [ { "id": "tabc1234", "type": "text", "x": 500, "y": -130, "text": "PIANO TERRA",
               "size": 38, "color": null, "bold": true, "rot": 0, "anchor": "middle" } ]
}
```

*(Esempio accorciato: `catShow` e `catName` contengono tutte e sette le categorie.)*

Gli identificativi di temi e categorie (`chiaro`, `soggiorno`…) sono in italiano in entrambe le lingue dell'interfaccia: un progetto salvato in inglese si apre senza problemi in italiano e viceversa.

<details>
<summary><b>Descrizione dei campi</b></summary>

**Progetto**

| Campo | Significato |
|---|---|
| `v` | Versione del formato (oggi `1`) |
| `name` | Nome del progetto |
| `theme` | `chiaro`, `caldo`, `minimal`, `blueprint` o `notte` |
| `grid` | `size` passo in cm, `snap` aggancio attivo, `show` griglia visibile |
| `show` | Visibilità generale ed etichette, come nella scheda Livelli |
| `catShow` / `catName` | Visibilità di oggetti e nomi per categoria (`aperture`, `soggiorno`, `cucina`, `camera`, `bagno`, `esterno`, `generici`) |

**Muro** (`walls`)

| Campo | Significato |
|---|---|
| `x1`, `y1`, `x2`, `y2` | Estremi dell'asse del muro |
| `thickness` | Spessore in cm |
| `color` | Colore (facoltativo, `#rrggbb`); se manca usa il tema |

**Stanza** (`rooms`)

| Campo | Significato |
|---|---|
| `name` | Nome |
| `points` | Vertici del poligono, `[[x, y], ...]` |
| `fillMode` | `theme`, `wall` (legato ai muri) o `custom` |
| `fill` | Colore usato con `fillMode: "custom"` |
| `opacity` | Da 0 a 1 |
| `stroke`, `strokeW` | Colore e spessore del bordo |
| `lx`, `ly` | Spostamento dell'etichetta rispetto al baricentro |
| `labelSize`, `labelColor`, `hideName` | Dimensione e colore dell'etichetta, nome nascosto |

**Oggetto** (`items`)

| Campo | Significato |
|---|---|
| `kind` | Tipo di oggetto della libreria (per esempio `sofa3`, `door`, `bedD`) |
| `cat` | Categoria |
| `name` | Nome mostrato in etichetta |
| `x`, `y` | Angolo in alto a sinistra **prima** della rotazione |
| `w`, `h` | Larghezza e profondità |
| `rot` | Rotazione in gradi attorno al centro |
| `fx`, `fy` | Specchiatura orizzontale e verticale |
| `fill`, `stroke`, `strokeW`, `radius`, `opacity` | Aspetto; `null` significa "usa il tema" |
| `showLabel`, `lx`, `ly`, `labelSize`, `labelColor` | Etichetta; `lx`/`ly` sono relativi al centro, `null` = posizione automatica |

**Quota** (`dims`)

| Campo | Significato |
|---|---|
| `x1`, `y1`, `x2`, `y2` | Punti misurati |
| `off` | Distanza della linea di quota dai punti misurati |
| `size` | Dimensione del testo |
| `sw` | Spessore della linea |
| `color` | Colore (facoltativo) |

**Testo** (`texts`)

| Campo | Significato |
|---|---|
| `x`, `y` | Punto di ancoraggio |
| `text` | Contenuto |
| `size`, `bold`, `color` | Aspetto |
| `rot` | Rotazione in gradi |
| `anchor` | `start`, `middle` o `end` |

</details>

---

## Compatibilità

Planim-inator richiede un browser recente che supporti JavaScript moderno (ES2020) e i Pointer Events: le versioni attuali di **Chrome**, **Edge**, **Firefox** e **Safari** vanno bene.

È pensato per un computer con **mouse e tastiera**: su tablet e telefono l'uso è limitato.

---

## Privacy

- **Nessuna richiesta di rete:** niente analisi, niente tracciamento, niente font o librerie caricati da internet.
- **Ripristino automatico** solo nella memoria locale del browser, sul tuo dispositivo.
- **I file** (`.json`, `.png`, `.svg`) vengono creati solo quando li scarichi tu.
- **Versione online:** la pagina viene scaricata dai server di GitHub Pages, come qualsiasi sito. Dopo il caricamento l'editor non invia niente: i tuoi disegni non lasciano il browser.

> **Se contribuisci al repository:** la pianta della tua casa è un dato personale. Il file [`.gitignore`](.gitignore) esclude già i progetti e le immagini salvati con il nome predefinito dell'editor, ma controlla sempre cosa stai per pubblicare.

---

## Limiti noti

- **Un piano per progetto:** per una casa su più piani usa un file per piano.
- **Solo muri dritti:** niente muri curvi.
- **Un solo progetto nel ripristino automatico:** per lavorare su più progetti usa **Salva** e **Apri**.
- **Annulla / Ripeti** ricorda le ultime 90 modifiche e si azzera quando apri un altro progetto.
- **I muri nuovi** nascono sempre con 10 cm di spessore: lo cambi dopo dal pannello.
- **I testi** si scrivono nella finestra di dialogo del browser.
- **Due lingue:** italiano e inglese. Per aggiungerne altre vedi [Tradurre l'interfaccia](#tradurre-linterfaccia).

---

## Per sviluppatori

Non c'è niente da installare né da compilare: modifica `index.html` e ricarica la pagina.

### Struttura del codice

Il file è diviso in tre parti: lo stile (`<style>`), la struttura dell'interfaccia (HTML) e lo script. Lo script è diviso in sezioni con un'intestazione commentata:

| Sezione | Contenuto |
|---|---|
| `utils` | Funzioni di supporto: geometria (area, baricentro, intersezioni), colori, formattazione delle misure |
| `lingue` | Il dizionario `STR` con tutti i testi in italiano e in inglese, la funzione `tx()` e la scelta della lingua |
| `temi` | La tabella `THEMES` con i colori di ogni tema |
| `categorie` / `libreria` | `CATS` (categorie) e `LIB` (oggetti con dimensioni predefinite) |
| `disegno forme` | `shape()`: il disegno SVG di ogni oggetto |
| `scena` | Lo stato del progetto `S`, la vista `view` e la selezione `sel` |
| `cronologia` | Annulla/ripeti con istantanee JSON e salvataggio automatico |
| `geometria` | Poligoni dei muri con giunzioni, ingombri, quote |
| `rilevamento stanze dai muri` | Grafo planare dei muri, ricerca delle facce chiuse, rientro di mezzo spessore |
| `render` / `overlay UI` | Generazione dell'SVG per livelli; maniglie e anteprime |
| `interazione` / `handle drag` / `strumenti di disegno` | Eventi del puntatore, trascinamenti, creazione degli elementi |
| `pannelli sx` / `pannello dx` | Libreria, Livelli e pannello delle proprietà |
| `tastiera` / `vista` | Scorciatoie, zoom e adattamento |
| `esportazione` / `salva / apri` | PNG, SVG e JSON |
| `scena demo` / `cambio di lingua` / `avvio` | L'appartamento di esempio, la traduzione dei nomi predefiniti e l'inizializzazione |

Il flusso è semplice: ogni modifica aggiorna `S`, poi `render()` ricostruisce l'SVG e `commit()` salva un'istantanea per annulla/ripeti e per il ripristino automatico.

### Tradurre l'interfaccia

Tutti i testi stanno nel dizionario `STR`, nella sezione `lingue` dello script. Ogni voce è una coppia `[italiano, inglese]`:

```js
'b.detect':['⌂ Rileva stanze','⌂ Detect rooms'],
'm.detected':[n=>`${n} stanze rilevate`, n=>`${n} rooms detected`],
```

- Nello script un testo si legge con `tx('chiave')`, o `tx('chiave', parametri…)` quando il valore è una funzione.
- Nell'HTML si usano gli attributi `data-i18n` (testo), `data-i18n-title` (suggerimento) e `data-i18n-html` (testo con markup).
- Le chiavi `def.*` sono i nomi predefiniti che finiscono nel progetto: cambiando lingua vengono tradotti anche nel disegno.
- I nomi degli oggetti della libreria e delle categorie stanno direttamente in `LIB` e `CATS`, sempre come coppie.

Per aggiungere una lingua: aggiungi il suo codice a `LANGS`, un terzo valore a ogni voce di `STR`, `LIB` e `CATS` e una `<option>` al menu `#lang`. Dove manca una traduzione viene usato l'italiano.

### Aggiungere un oggetto alla libreria

1. Aggiungi una voce a `LIB`:
   ```js
   {k:'piano', c:'soggiorno', n:['Pianoforte','Piano'], w:150, h:60},
   ```
   `k` è l'identificativo, `c` la categoria, `n` il nome in italiano e in inglese, `w` e `h` le misure in cm.
2. Aggiungi un `case` in `shape(kind, w, h, st)` che restituisca l'SVG dell'oggetto, disegnato tra `(0,0)` e `(w,h)` con il **fronte rivolto verso il basso** (+y). Le funzioni `L`, `R`, `C`, `E` e `P` disegnano linee, rettangoli, cerchi, ellissi e percorsi con lo stile dell'oggetto.
3. Se l'oggetto non deve avere il rettangolo di base, aggiungi il suo identificativo a `NO_BASE`.
4. Se è una porta o una finestra che deve agganciarsi ai muri, aggiungilo a `OPEN_KINDS`.

### Aggiungere un tema

1. Aggiungi una voce a `THEMES` con i colori `bg`, `grid`, `gridM`, `wall`, `room`, `ink`, `open`, `fill` e `stroke`.
2. Aggiungi la relativa `<option>` al menu `#theme` nella barra in alto, con `data-i18n="th.<id>"`.
3. Aggiungi il nome del tema in `STR`: `'th.<id>':['Nome italiano','English name']`.

---

## Contribuire

Segnalazioni e proposte sono benvenute.

- **Bug e idee:** apri una [issue](https://github.com/FrancescoFdd5/Planim-inator/issues) descrivendo cosa hai fatto, cosa ti aspettavi e cosa è successo. Se puoi, allega un progetto `.json` che riproduce il problema, **senza dati personali**.
- **Modifiche al codice:** fai un fork, crea un branch e apri una pull request.

Per mantenere lo spirito del progetto:
- tutto resta in **un solo file** `index.html`;
- **nessuna dipendenza** esterna e nessuna richiesta di rete;
- interfaccia in **italiano e inglese**: ogni testo nuovo va scritto in entrambe le lingue;
- prima di aprire la pull request, prova le modifiche nei principali browser.

---

## Licenza

Distribuito con licenza **MIT**: puoi usarlo, modificarlo e ridistribuirlo liberamente, anche per scopi commerciali, mantenendo l'avviso di copyright. Il testo completo è nel file [LICENSE](LICENSE).

---

## Autore

Creato dal **Console di Spilamberto**.
