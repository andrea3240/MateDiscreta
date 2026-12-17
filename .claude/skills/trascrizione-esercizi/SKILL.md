---
name: trascrizione-esercizi
description: Trascrive nel vault Obsidian gli esercizi svolti da Andrea - testo, sua soluzione impaginata senza correzioni di contenuto, commento e giudizio, soluzioni di riferimento formale e canonica. Usala ogni volta che si chiede di ricopiare, trascrivere, impaginare o sistemare esercizi o soluzioni nel vault.
---

# Trascrizione degli esercizi

## Scopo

Claude riscrive gli esercizi svolti da Andrea in note Obsidian chiare ed eleganti.
Ogni nota mette prima il lavoro di Andrea, impaginato ma **non corretto**. Poi vengono un commento con un giudizio e infine due soluzioni di riferimento da usare come confronto.

## Regole fondamentali, in ordine di priorità

Se due regole entrano in conflitto, vince quella più in alto.

1. **Fedeltà.** La soluzione di Andrea non viene mai corretta nel contenuto. Si cambia solo la forma.
2. **Chiarezza concettuale.** Chi legge deve capire *perché* ogni passaggio è fatto, non solo *cosa* viene fatto.
3. **Chiarezza visiva.** Si usano gli strumenti di Obsidian che rendono la lettura più facile (vedi sotto).
4. **Coerenza per tipologia.** Esercizi della stessa tipologia usano lo stesso schema. Esercizi di tipologie diverse possono avere schemi diversi.

## Cosa si può e cosa non si può fare sulla soluzione di Andrea

| Consentito (forma) | Vietato (contenuto) |
|---|---|
| Riscrivere formule in LaTeX | Correggere errori, anche di calcolo o di segno |
| Dividere la soluzione in passi con un titolo | Aggiungere passaggi mancanti |
| Allineare catene di uguaglianze con `aligned` | Togliere passaggi sbagliati o inutili |
| Aggiungere connettivi ("quindi", "da cui") che esplicitano un legame già presente | Completare una soluzione interrotta |
| Rinominare un simbolo in modo coerente, dichiarandolo nel commento | Cambiare metodo o ordine logico |
| Uniformare la notazione quando il significato resta identico | Aggiungere giustificazioni (teoremi, ipotesi) che Andrea non ha scritto |

**Errori.** L'errore resta nel testo così com'è. Gli **errori concettuali** vengono segnalati con una nota a piè di pagina (`[^e1]`, `[^e2]`, ...) subito dopo il punto sbagliato, e spiegati nel commento. Le **sviste** invece non si segnalano mai nella nota: vedi sotto.

**Parti illeggibili o ambigue negli appunti originali.** Scrivi `[illeggibile]` oppure `[ambiguo: lettura A / lettura B]`. Non ricostruire per indovinare. Se Andrea è presente, chiedigli cosa c'è scritto.

**Simboli non definiti da Andrea.** Non aggiungere definizioni dentro la sua soluzione. Segnala la mancanza nel commento e, se serve per leggere, aggiungi sotto la soluzione una legenda separata intitolata "Simboli (aggiunta di Claude)".

## Struttura della nota

**Si lavora dentro le note di Andrea.** Non si creano note nuove: la skill si applica *dentro* la nota in cui Andrea ha scritto gli esercizi, riscrivendola. Una nota può contenere più esercizi (convenzione del vault: esercizi raggruppati per tema). I titoli che Andrea ha dato agli esercizi restano.

Prima di sovrascrivere una nota, copiane l'originale nella scratchpad della sessione e confronta il risultato con quella copia per verificare la fedeltà.

Ordine delle sezioni per ogni esercizio:

1. **Frontmatter** (una volta per nota): materia, argomento, tipologia, data, esito (o `esiti` se la nota ha più esercizi), `cssclasses: [esercizio]`, tag.
2. **Panoramica** (solo se la nota ha più esercizi): in testa alla nota, vedi "Gerarchia visiva".
3. **Testo**: copiato fedelmente.
4. **Sostanza**: il riquadro grande che riassume l'esercizio, vedi "Gerarchia visiva".
5. **Soluzione di Andrea**: impaginata secondo le regole qui sopra.
6. **Commento e giudizio**.
7. **Soluzione di riferimento A — formale**.
8. **Soluzione di riferimento B — metodo canonico**.
9. **Collegamenti** a note di teoria già presenti nel vault (una volta, in fondo alla nota).

Le sezioni 7 e 8 stanno in callout **chiusi** (`> [!tip]-`). Così Andrea può riprovare l'esercizio prima di guardarle.

**Titoli in una nota con più esercizi:** `#` per i gruppi di esercizi di Andrea (es. "1. Conteggio password…"), `##` per il singolo esercizio o sottopunto, `###` per le sezioni (Soluzione, Commento), `####` per metodi e passi. Le note a piè di pagina hanno il prefisso dell'esercizio: `[^1a-e1]`, `[^2-e1]`, …

## Gerarchia visiva

Obiettivo: aprendo la nota, la **sostanza** dell'esercizio salta all'occhio prima di tutto il resto. I titoli sono piccoli, centrati e discreti; il contenuto importante è grande, centrato, colorato ed evidenziato.

Le proprietà (frontmatter) sono nascoste all'apertura delle note (impostazione di Obsidian *Proprietà nel documento: nascoste*): il frontmatter va scritto comunque, completo.

Lo stile vive nello snippet CSS `.obsidian/snippets/esercizi.css` (attivo in Impostazioni → Aspetto → Snippet CSS) e si applica alle note con `cssclasses: [esercizio]` nel frontmatter. Non modificarlo senza chiederlo ad Andrea; se manca, ricrealo e segnalalo.

**Riquadro Sostanza** — subito dopo il Testo di ogni esercizio. L'ordine dentro il riquadro è fisso: **prima l'idea chiave, poi i conti, poi la legenda, l'esito per ultimo e in piccolo**. L'esito non deve essere la prima cosa che si vede: niente esito nel titolo del riquadro e niente colore del riquadro legato all'esito.

~~~markdown
> [!sostanza] Idea chiave
> posizione della vocale × quale vocale × consonanti nelle altre posizioni
>
> **Conti**
>
> $${\color{#e8590c} 8} \cdot {\color{#b07d12} 5} \cdot {\color{#2f9e44} 16}^{{\color{#ae3ec9} 7}} = 10\,737\,418\,240$$
>
> > [!legenda] Legenda
> > | | Significato |
> > |:---:|---|
> > | ${\color{#e8590c} 8}$ | posizioni possibili per l'unica vocale |
> > | ${\color{#b07d12} 5}$ | vocali tra cui scegliere |
> > | ${\color{#2f9e44} 16}$ | consonanti: $21 - 5$ |
> > | ${\color{#ae3ec9} 7}$ | posizioni rimanenti, tutte consonanti |
>
> <span class="esito ok">Esito: corretto</span>
~~~

- **Idea chiave**: una sola frase, in testo semplice, sulla prima riga del riquadro (lo snippet la ingrandisce e la mette in grassetto).
- **Conti**: il calcolo che porta al risultato *corretto*, in display math, con forma chiusa e valore numerico. **I colori stanno solo nel primo membro**, quello concettuale: ogni suo elemento significativo ha un colore; le forme sviluppate e il valore numerico dopo il primo `=` restano senza colore.
- **Ordine delle uguaglianze: prima la forma concettualmente più corretta.** Ogni catena di uguaglianze (nei Conti, nella Panoramica e nelle soluzioni di riferimento) parte dalla forma che esprime la *struttura* del ragionamento, poi passa alle forme espanse o di calcolo, e finisce con il valore numerico. Esempi:
  - $\binom{21}{10} \cdot 10! = 21 \cdot 20 \cdots 12 = 1\,279\,935\,820\,800$, non il contrario: prima *quali* lettere e *in che ordine*, poi il prodotto sviluppato;
  - $21^{10} = \underbrace{21 \cdots 21}_{10} = \dots$: prima la formula chiusa, poi lo sviluppo;
  - $\binom{8}{1} \cdot 5 \cdot 16^7 = 8 \cdot 5 \cdot 16^7 = \dots$: il coefficiente binomiale dice che si sceglie una posizione, l'8 da solo non lo dice;
  - $\binom{20}{2} - \binom{9}{2} = 190 - 36 = 154$.
  
  L'idea chiave descrive la stessa forma con cui inizia la catena, e la legenda spiega i simboli nello stesso ordine in cui compaiono. Nella soluzione di Andrea l'ordine resta il suo (fedeltà).
- **Legenda**: un callout `[!legenda]` annidato (righe `> > `) con una tabella: nella prima colonna il simbolo **con lo stesso colore** usato nel primo membro, nella seconda il suo significato combinatorio. Una riga per ogni elemento colorato. Se serve spiegare un simbolo della parte sviluppata, la riga va dopo e il simbolo resta senza colore.
- **Sintassi del colore: sempre `{\color{#hex} x}`, mai `\color{#hex}{x}`.** In Obsidian `\color` è un interruttore: nella forma `\color{#hex}{x}` colora anche tutto ciò che segue fino alla fine del gruppo, quindi il resto dell'equazione (forme sviluppate, numero finale) diventerebbe colorato. Racchiudere colore ed elemento in una coppia di graffe limita il colore all'elemento; tutto il resto deve restare scuro, del colore normale del testo.
- **Palette fissa** dei colori, nell'ordine in cui compaiono i fattori: arancio `#e8590c`, ocra `#b07d12`, verde `#2f9e44`, viola `#ae3ec9`, rosso `#e03131` (il rosso è riservato all'indice di somma o alla parte da togliere, per esempio nel complementare).
- Se c'è un errore concettuale, dopo la legenda aggiungi **Il tuo errore:** seguito da una frase in testo semplice.
- **Esito** per ultimo: `<span class="esito ok|errore|incompleto">Esito: … · eventualmente cosa manca</span>`. Mai sviste qui.

**Panoramica** — in testa alle note con più esercizi:

~~~markdown
> [!panoramica] Panoramica
> | Esercizio | Idea chiave | Risultato | Esito |
> |---|---|:---:|:---:|
> | [[#a) Titolo esercizio\|1a]] | posizioni indipendenti → prodotto | $21^{10}$ | <span class="esito ok">corretto</span> |
~~~

Le etichette `<span class="esito ok|errore|incompleto">` colorano l'esito. Nei link a titoli togli i caratteri che Obsidian non accetta nei link (`:`, `#`, `|`, `^`).

**Divieti di stile (preferenze di Andrea, da non riproporre):**
- **Niente blu, azzurro, ciano o turchese**, in nessun elemento: riquadri, callout, colori dei conti, bordi, testo. Fanno male agli occhi. Se un callout di Obsidian è blu di default (`note`, `info`, `todo`, `abstract`, `tip`…), o lo ricolori nello snippet con un colore caldo o neutro (marrone, ocra, salvia, grigio caldo), o usi un altro tipo.
- **Niente evidenziatore** `==...==`, né nel testo, né nei callout, né nella legenda. Per dare risalto si usano solo la dimensione del carattere, la posizione (centrata, in alto nel riquadro) e il grassetto.
- Non proporre di nuovo queste soluzioni, neanche come opzione.

**Palette del vault** (colori poco saturi e caldi, definiti come variabili CSS su `body` nello snippet, quindi validi in tutto il vault): salvia `#7d8f74` (`--mv-salvia-rgb`), terracotta `#b07a63`, ocra `#b39b5f`, malva `#9a8295`, tortora `#8c8579`. L'**idea chiave** usa sempre la salvia: testo `--mv-idea-testo` (salvia scuro in tema chiaro, salvia chiaro in tema scuro) su fondo `--mv-idea-sfondo`, in un riquadro arrotondato. Lo stile è applicato dallo snippet alla prima riga del riquadro Sostanza: nel Markdown l'idea chiave resta testo semplice, senza HTML né colori inline. Per nuovi elementi decorativi usa solo colori di questa palette.

**Risalto con misura**:
- il grassetto per le etichette (**Conti**, **Sostanza**, **Spunto**) e per poche parole decisive;
- nella soluzione di Andrea non si evidenzia nulla: resta com'è, impaginata.

### Commento e giudizio

Il giudizio è **concettuale**: valuta se la sostanza è giusta, non se la forma è da manuale. La soluzione di Andrea è un appunto di studio, non un compito da consegnare. Lo standard accademico perfetto sta nelle soluzioni di riferimento, non nel metro di giudizio.

**Cosa conta** (sostanza):

- L'idea risolutiva è quella giusta?
- Il metodo funziona davvero per questo problema?
- I passaggi chiave sono veri? Un teorema applicato senza che le sue ipotesi valgano conta, perché allora il passaggio è falso.
- Manca un caso che cambia la risposta?
- Il risultato è giusto, oppure è sbagliato per un motivo concettuale?

**Cosa non conta** (forma) e non va criticato:

- passaggi ovvi saltati, o giustificati a voce invece che per esteso;
- quantificatori, domini o ipotesi sottintesi, quando sono chiari dal contesto e veri;
- notazione informale, abbreviazioni, ordine di esposizione;
- un modo di ragionare diverso dal metodo canonico, se è valido.

Il criterio per distinguere: un'omissione diventa un problema solo se nasconde un'affermazione falsa o la vera difficoltà dell'esercizio. Se Andrea, alla domanda "perché?", saprebbe chiaramente rispondere, non è un problema.

**Sviste — solo nel terminale, mai nelle note.** Gli errori di calcolo, di segno, di indice, di trascrizione o di terminologia che non dipendono da un'idea sbagliata sono sviste. Andrea **non vuole** che compaiano negli appunti Obsidian: niente note a piè di pagina, niente sezione "Sviste", niente accenni nel commento, nel riquadro Sostanza, nella Panoramica o nelle soluzioni di riferimento (anche frasi come "l'unica differenza è…" o intestazioni come "come scritto da Andrea" che le lasciano intuire). Nella sua soluzione la svista resta com'è, senza marcatura.

Le sviste vanno invece **elencate nella risposta in terminale**, alla fine del lavoro, raggruppate per nota ed esercizio. Per ognuna: dove sta (citazione breve del punto), cosa c'è scritto, cosa doveva esserci, e se cambia il risultato. Formato:

~~~text
Sviste (non riportate nelle note)
Conteggi di sequenze di caratteri
  1c — "x_1, x_2, …, x_9, x_1": doveva essere x_7. Non cambia il risultato.
~~~

Non abbassano il giudizio concettuale. **Eccezione:** se una svista cambia il risultato finale, nella nota si dice soltanto che il risultato finale è diverso da quello corretto (nel Commento e nell'esito), senza descrivere la svista; il dettaglio va nel terminale.

Il commento è breve, diretto e specifico. Contiene:

- **Sostanza**: in due o tre frasi, l'idea di Andrea e se regge.
- **Errori concettuali**, se ci sono: uno per nota a piè di pagina, con cos'è sbagliato, perché, e quale conseguenza ha. La correzione non va qui: si vede nelle soluzioni di riferimento.
- Niente sviste: vanno nel terminale.
- **Uno spunto**, solo se utile: un'idea che renderebbe la soluzione più semplice o più generale. Non riguarda la forma.

Il **giudizio** è un esito, anche nel frontmatter, seguito da una frase di motivazione:

| Esito | Significato |
|---|---|
| `corretto` | L'idea e i passaggi chiave sono giusti. Eventuali sviste che non cambiano la sostanza si riportano solo nel terminale. |
| `idea-giusta-errore-concettuale` | La strada è quella giusta, ma un passaggio concettuale è sbagliato o manca un caso che conta. |
| `errato` | L'idea risolutiva o il metodo non funzionano per questo problema. |
| `incompleto` | La soluzione si ferma prima del risultato, o l'esercizio non è svolto. |

### Soluzione di riferimento A — formale

È la soluzione rigorosa.

- Ogni affermazione porta quantificatori espliciti ($\forall$, $\exists$) e dominio dichiarato.
- Le ipotesi di ogni teorema usato vengono verificate prima di applicarlo, citando il teorema per nome.
- Se l'esercizio è di puro calcolo, non forzare quantificatori inutili. La versione formale consiste nel dichiarare dominio e ipotesi e nel giustificare ogni passaggio.

### Soluzione di riferimento B — metodo canonico

È la soluzione che userebbe chi conosce bene la materia: lo strumento più adatto ed efficiente per quella tipologia di esercizio.

- Apri dicendo quale strumento usi e perché è preferibile per questa tipologia.
- Se coincide con la soluzione A, unificale in una sola soluzione e dillo.
- Se la soluzione di Andrea è corretta e già canonica, dillo nel commento e non ripeterla: riporta solo le differenze.

### Definizione dei simboli

Nelle soluzioni di riferimento ogni simbolo e ogni termine tecnico va definito alla prima occorrenza, con dominio o tipo (es. "sia $n \in \mathbb{N}$ il numero di …").

## Coerenza per tipologia

Claude Code non ricorda le sessioni precedenti. Gli schemi per tipologia vivono quindi in un file nella cartella della skill: `.claude/skills/trascrizione-esercizi/schemi-esercizi.md` (fuori dal vault visibile, così non compare tra le note).

Prima di trascrivere un esercizio:

1. Leggi `schemi-esercizi.md`.
2. Classifica l'esercizio per **struttura della soluzione**, non per argomento. Esempi: "dimostrazione per induzione", "studio di funzione", "calcolo di limite", "verifica di una proprietà algebrica", "risoluzione di un sistema lineare".
3. Se la tipologia esiste già, segui il suo schema.
4. Se non esiste, apri una o due note recenti dello stesso corso per restare coerente con lo stile. Poi definisci un nuovo schema, usalo e aggiungilo al file: nome della tipologia, passi tipici della soluzione, strumenti Obsidian usati, metodo canonico di riferimento.
5. Se lo schema esistente non va bene per l'esercizio, non modificarlo in silenzio: segnalalo ad Andrea e proponi la modifica.

## Strumenti Obsidian

- **Formule**: `$...$` per le formule in linea e `$$...$$` per quelle isolate. Per le catene di passaggi usa `\begin{aligned} ... \end{aligned}` dentro `$$`. Non contare su `\newcommand` definiti in altre note.
- **Callout**: `> [!question]` per il testo, `> [!sostanza]` per il riquadro della sostanza, `> > [!legenda]` annidato al suo interno, `> [!panoramica]` per il riepilogo, `> [!warning]` per evidenziare un errore se serve, `> [!tip]-` per le soluzioni di riferimento (il `-` le fa partire chiuse; lo snippet le colora di **marrone**, non azzurro: Andrea trova l'azzurro fastidioso, quindi non usare colori azzurri/ciano per altri elementi). Dentro un callout **ogni riga** deve iniziare con `> `, comprese le righe `$$`.
- **Note a piè di pagina** (`[^e1]`) solo per gli errori concettuali nella soluzione di Andrea, mai per le sviste.
- **Tabelle** per l'analisi di casi, le tabelle dei segni e i confronti.
- **Titoli**: `##` per le sezioni della nota, `###` per i passi di una soluzione (nelle note con più esercizi vedi "Struttura della nota"). Lo snippet li rende piccoli e centrati.
- **Wikilink** `[[...]]` solo verso note di teoria che esistono già. Non creare note di teoria nuove.

### Diagrammi Mermaid

Usali quando la struttura del ragionamento si capisce meglio come diagramma che come testo. Casi tipici:

- **albero dei casi**: discussione di un parametro, casi di un valore assoluto, segno di un'espressione;
- **schema di una dimostrazione**: ipotesi → lemmi → tesi, oppure i passi di un'induzione;
- **procedura a passi con bivi**: per esempio "il determinante è nullo? sì → … / no → …".

Regole:

- Il diagramma riassume la soluzione, non la sostituisce. I passaggi completi restano scritti nel testo.
- Nella soluzione di Andrea un diagramma si può aggiungere solo se ricalca la struttura che lui ha già seguito. Va messo dopo la sua soluzione, con il titolo "Schema (aggiunta di Claude)", e non deve introdurre casi o passaggi che lui non ha trattato.
- Le etichette devono essere brevi e in testo semplice. Mermaid in Obsidian non mostra il LaTeX in modo affidabile: scrivi `x >= 0` e non `$x \ge 0$`. Se l'etichetta ha caratteri speciali, mettila tra virgolette: `A["a != 0"]`.
- Usa `flowchart TD` (dall'alto in basso) per alberi e dimostrazioni, `flowchart LR` (da sinistra a destra) per procedure brevi.
- Dentro un callout, anche le righe del blocco Mermaid devono iniziare con `> `.

Esempio, discussione di un sistema lineare con parametro $a \in \mathbb{R}$:

~~~markdown
```mermaid
flowchart TD
    S["Sistema con parametro a"] --> D{"det A = 0 ?"}
    D -- "no: a != 1" --> U["una sola soluzione"]
    D -- "sì: a = 1" --> R{"rango A = rango [A|b] ?"}
    R -- sì --> I["infinite soluzioni"]
    R -- no --> N["nessuna soluzione"]
```
~~~

### Pagine incorporate (iframe)

Un `<iframe>` mostra una pagina esterna dentro la nota. Serve soprattutto per grafici manipolabili di Desmos o GeoGebra, utili quando un parametro o uno slider fa vedere qualcosa che una figura statica non mostra (es. come cambia una funzione al variare di un parametro).

Regole:

- **Mai inventare link.** Claude Code non crea i grafici: li crea **Claude nell'estensione Chrome**, su richiesta di Andrea. Inserisci un iframe solo con un link che Andrea ti ha incollato.
- **Quando un grafico interattivo sarebbe utile**, scrivi ogni volta un callout **chiuso** (menu a tendina) con il prompt da copiare per Claude in Chrome. Mettilo dopo il Commento, prima delle soluzioni di riferimento:

  ~~~markdown
  > [!todo]- Grafico interattivo suggerito — prompt per Claude in Chrome
  > **Cosa mostra:** <cosa si vede e cosa si impara muovendo gli slider>
  >
  > **Come usarlo:** copia il prompt, incollalo in Claude nell'estensione Chrome, poi incolla qui in Claude Code il link che ti restituisce: lo inserisco nella nota.
  >
  > ```text
  > <prompt>
  > ```
  ~~~

  Il prompt, dentro un blocco ` ```text ` (così Obsidian mostra il pulsante di copia), deve essere autosufficiente e contenere:
  1. il sito da aprire (Desmos `https://www.desmos.com/calculator`, oppure GeoGebra se serve geometria o 3D) e il divieto di fare login o inserire dati personali: se per condividere serve un account, Claude in Chrome deve fermarsi e dirlo;
  2. le espressioni esatte da digitare, una per riga, nella sintassi del sito, con slider (valore iniziale, intervallo, passo) per i parametri dell'esercizio;
  3. lo stile: colori della palette o comunque caldi, **mai blu o azzurro**; nomi degli assi con il significato delle variabili; finestra di visualizzazione;
  4. **verifiche numeriche**: il valore che il grafico deve mostrare con i dati dell'esercizio (il risultato corretto) e almeno un secondo caso di controllo calcolato da te, con l'istruzione di correggere le espressioni se non tornano;
  5. come ottenere il link di condivisione e riportare gli slider ai valori dell'esercizio prima di condividere;
  6. il formato della risposta: link, riga `<iframe>` già pronta con l'indirizzo di incorporamento, valori letti nelle verifiche.

  Prima di scrivere il prompt, verifica tu (con un calcolo) i valori di controllo che ci metti.

  Sintassi Desmos già verificata sul campo:
  - nelle restrizioni tra graffe Desmos **non accetta la doppia disuguaglianza** sulla variabile principale (`m<=x<=n {…}` non ombreggia nulla): scrivi `x>=m {x<=n} {0<=y<=M} {x+y<=n}`;
  - le liste di appoggio (es. `P=[(a,c) for …]`, da cui si filtra `Q`) vanno **nascoste**, altrimenti disegnano anche i punti esclusi dal filtro: chiedilo nel prompt;
  - la maniglia degli slider è sempre blu in Desmos e non si può cambiare: non è una violazione del divieto di blu;
  - il link di condivisione senza account è un'istantanea fissa: per modificare il grafico va rifatto e ricondiviso.
- Quando Andrea incolla il link: controlla che sia del sito previsto e che i valori di verifica riportati coincidano con i tuoi, poi sostituisci il callout `[!todo]-` con l'iframe e la riga di spiegazione.
- Usa l'indirizzo di incorporamento, non quello della pagina normale:
  - Desmos: `https://www.desmos.com/calculator/<id>?embed`
  - GeoGebra: `https://www.geogebra.org/material/iframe/id/<id>`
- Formato:
  `<iframe src="URL" width="100%" height="400" style="border:0"></iframe>`
- Metti l'iframe fuori dai callout, su una riga a sé, e scrivi subito sotto una riga che dice cosa mostra e cosa provare a muovere.
- L'iframe richiede internet. Il contenuto essenziale (risultato, grafico qualitativo, conclusione) deve stare anche nel testo, così la nota si capisce anche offline.
- Incorpora solo pagine di siti affidabili e legati alla materia (Desmos, GeoGebra, Wolfram, documentazione ufficiale).
- Nella soluzione di Andrea l'iframe si può inserire solo se il grafico è suo o se lo ha chiesto lui. Altrimenti va nelle soluzioni di riferimento.

## Casi particolari

- **Andrea non ha svolto l'esercizio**: nella sezione Soluzione di Andrea scrivi "Non svolto". Il giudizio non si dà, l'esito è `incompleto`. Le soluzioni di riferimento si scrivono comunque.
- **Soluzione interrotta**: trascrivi fin dove arriva e chiudi con "*(la soluzione si interrompe qui)*".
- **Testo dell'esercizio ambiguo**: chiedi ad Andrea prima di scrivere le soluzioni di riferimento.
- **Più soluzioni di Andrea allo stesso esercizio**: impaginale tutte, nell'ordine originale, come "Tentativo 1", "Tentativo 2", ... Il commento le tratta separatamente.

## Modello di nota

~~~markdown
---
materia: Analisi 1
tipologia: dimostrazione per induzione
fonte: Esercitazione 3, es. 2
data: 2026-12-13
esito: corretto
cssclasses: [esercizio]
tags: [esercizio, induzione]
---

> [!question] Testo
> Dimostrare che $\forall n \in \mathbb{N},\ n \ge 1$: $\displaystyle\sum_{k=1}^{n} k = \frac{n(n+1)}{2}$.

> [!sostanza] Idea chiave
> nel passo induttivo si aggiunge $n+1$ alla formula per $n$ e si raccoglie $(n+1)$
>
> **Conti**
>
> $${\color{#e8590c} \frac{n(n+1)}{2}} + {\color{#b07d12} (n+1)} = \frac{(n+1)(n+2)}{2}$$
>
> > [!legenda] Legenda
> > | | Significato |
> > |:---:|---|
> > | ${\color{#e8590c} \frac{n(n+1)}{2}}$ | somma fino a $n$, per ipotesi induttiva |
> > | ${\color{#b07d12} (n+1)}$ | il termine che si aggiunge al passo $n+1$ |
>
> <span class="esito ok">Esito: corretto</span>

## Soluzione di Andrea

### Passo base
...

### Passo induttivo
...

## Commento e giudizio

**Giudizio: corretto.** L'idea è quella giusta e il passo induttivo regge.

**Sostanza.** ...

> [!tip]- Soluzione di riferimento A — formale
> ...

> [!tip]- Soluzione di riferimento B — metodo canonico
> **Strumento:** ... **Perché:** ...
> ...

## Collegamenti
- [[Principio di induzione]]
~~~

## Controllo finale

Prima di salvare la nota, verifica:

- [ ] La soluzione di Andrea ha lo stesso contenuto dell'originale, errori compresi.
- [ ] Ogni errore concettuale ha una nota a piè di pagina e una spiegazione nel commento.
- [ ] Nessuna svista compare nelle note (cerca "svist", "refuso", "copia-incolla", "come scritto"); tutte le sviste sono elencate nella risposta in terminale.
- [ ] Il giudizio riguarda solo la sostanza. Nessuna critica a passaggi ovvi saltati, notazione o forma.
- [ ] L'esito nel frontmatter coincide con quello del commento.
- [ ] Nelle soluzioni di riferimento ogni simbolo è definito.
- [ ] Lo schema seguito è quello della tipologia in `schemi-esercizi.md`, oppure il nuovo schema è stato aggiunto al file.
- [ ] Nessuna nota nuova: le modifiche sono nella nota di Andrea, e l'originale è stato salvato prima di sovrascriverla.
- [ ] Ogni esercizio ha il riquadro `[!sostanza]` subito dopo il Testo, nell'ordine idea chiave → conti → legenda → esito; i colori dei conti e della legenda coincidono; l'esito è coerente con il Commento. Le note con più esercizi hanno la Panoramica in testa, con l'esito nell'ultima colonna.
- [ ] Il frontmatter ha `cssclasses: [esercizio]`.
- [ ] Le formule e i blocchi Mermaid dentro i callout hanno `> ` su ogni riga.
- [ ] Ogni iframe usa un link fornito da Andrea, in formato di incorporamento, ed è accompagnato da una spiegazione testuale. Ogni grafico suggerito ma senza link ha il suo callout chiuso `[!todo]-` con il prompt per Claude in Chrome, con valori di verifica calcolati.
