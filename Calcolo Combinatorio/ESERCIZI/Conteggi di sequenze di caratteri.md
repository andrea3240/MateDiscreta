---
materia: Matematica Discreta
argomento: Calcolo combinatorio
tipologia: [conteggio per scelte successive, conteggio per partizione in casi disgiunti]
data: 2026-12-13
esiti:
  - "1a: corretto"
  - "1b: corretto"
  - "1c: corretto"
  - "1d: corretto"
  - "2: idea-giusta-errore-concettuale"
cssclasses: [esercizio]
tags: [esercizio, combinatoria, regola-del-prodotto, regola-della-somma]
---

> [!panoramica] Panoramica
> | Esercizio | Idea chiave | Risultato | Esito |
> |---|---|:---:|:---:|
> | [[#a) Parole di 10 lettere\|1a]] | posizioni indipendenti → prodotto | $21^{10}$ | <span class="esito ok">corretto</span> |
> | [[#b) Parole di 10 lettere senza ripetizioni\|1b]] | quali lettere × in che ordine | $\binom{21}{10}\,10!$ | <span class="esito ok">corretto</span> |
> | [[#c) Parole di 8 lettere con prima lettera uguale all'ultima\|1c]] | l'ultima lettera è fissata dalla prima | $21^{7}$ | <span class="esito ok">corretto</span> |
> | [[#d) Parole di 8 lettere con esattamente una vocale\|1d]] | posizione × vocale × consonanti | $\binom{8}{1} \cdot 5 \cdot 16^{7}$ | <span class="esito ok">corretto</span> |
> | [[#2. Conteggio password Combinazioni di caratteri che soddisfano dei vincoli\|2]] | casi per n. di cifre, prodotto in ogni caso | $\sum_{k=1}^{3} \binom{8}{k} 10^{k} 26^{8-k}$ | <span class="esito errore">errore concettuale</span> |

# 1. Conteggio combinazioni parole al variare di lettere dell'alfabeto con vincoli

## a) Parole di 10 lettere

> [!question] Testo
> Usando l'alfabeto italiano, quante parole di 10 lettere si possono formare? (sono presenti 21 lettere differenti, di cui 5 vocali)

> [!sostanza] Idea chiave
> 10 posizioni indipendenti, 21 scelte ciascuna → regola del prodotto
>
> **Conti**
>
> $${\color{#e8590c} 21}^{{\color{#b07d12} 10}} = \underbrace{21 \cdot 21 \cdots 21}_{10\ \text{volte}} = 16\,679\,880\,978\,201$$
>
> > [!legenda] Legenda
> > | | Significato |
> > |:---:|---|
> > | ${\color{#e8590c} 21}$ | lettere disponibili in **ogni** posizione (ripetizioni ammesse) |
> > | ${\color{#b07d12} 10}$ | numero di posizioni = lunghezza della parola |
>
> <span class="esito ok">Esito: corretto · tre metodi, tutti validi</span>

### Soluzione di Andrea

#### Metodo 1 — regola del prodotto

Ci sono 21 scelte diverse per la prima lettera, 21 scelte per la seconda e così via. Inoltre, tutte le scelte sono tra loro indipendenti. Dalla regola del prodotto segue che ci sono in totale $21^{10}$ diverse parole.

#### Metodo 2 — la parola come fila di variabili

Considera il problema vedendo la parola come una fila di 10 variabili $x_1, \dots, x_{10}$ una accanto all'altra: ognuna ha 21 possibili valori. Chiaramente ogni valore di una variabile è indipendente dai valori di ogni altra variabile, allora ci sono 21 possibili opzioni per la prima variabile aleatoria, 21 possibili opzioni per la seconda variabile aleatoria, ecc., da cui le possibili parole sono

$$
\underbrace{21 \cdot 21 \cdot 21 \cdots 21}_{\text{10 volte, una per ogni lettera della parola}}
$$

#### Metodo 3 — prodotto cartesiano

Considera $A = \{a, b, c, d, \dots, z\}$. Chiaramente $A$ è l'insieme di tutte le possibili lettere, e il numero di lettere che possono stare in una posizione di una parola non è altro che la cardinalità di $A$. Allora una parola di 10 lettere è equivalente al prodotto insiemistico di $A$ con se stesso per 10 volte, e il numero di possibili parole di 10 lettere è la cardinalità dello spazio prodotto. Visto che la cardinalità dello spazio prodotto è il prodotto delle cardinalità e che $|A| = 21$, risulta che il risultato è $21^{10}$.

### Commento e giudizio

**Giudizio: corretto.** Tre strade diverse, tutte valide, tutte arrivano a $21^{10}$.

**Sostanza.** L'idea chiave è che ogni posizione si riempie indipendentemente dalle altre, quindi si moltiplica. Il metodo 1 è il conteggio canonico; il metodo 3 è il più solido perché identifica *esattamente* l'insieme delle parole con $A^{10}$, e da lì il conteggio è un teorema sulle cardinalità. Il metodo 2 è la stessa idea del metodo 1 con un linguaggio diverso.

**Spunto.** Il metodo 3 è quello che si generalizza meglio: ogni volta che riesci a scrivere l'insieme da contare come prodotto cartesiano (o come insieme di funzioni $\{1,\dots,k\} \to A$), il conteggio è immediato.

> [!tip]- Soluzione di riferimento A — formale
> Sia $\Sigma$ l'alfabeto italiano, con $|\Sigma| = 21$. Una parola di 10 lettere è una sequenza ordinata $(w_1, \dots, w_{10})$ con $w_i \in \Sigma$ per ogni $i \in \{1, \dots, 10\}$. Quindi l'insieme delle parole è
> $$
> W = \Sigma^{10} = \underbrace{\Sigma \times \dots \times \Sigma}_{10}.
> $$
> **Teorema (cardinalità del prodotto cartesiano).** Per insiemi finiti $A_1, \dots, A_k$ vale $|A_1 \times \dots \times A_k| = |A_1| \cdots |A_k|$.
> *Ipotesi:* $\Sigma$ è finito. Verificata.
>
> Applicandolo con $A_i = \Sigma$ per ogni $i$:
> $$
> |W| = |\Sigma|^{10} = 21^{10} = 16\,679\,880\,978\,201.
> $$

> [!tip]- Soluzione di riferimento B — metodo canonico
> **Strumento:** disposizioni con ripetizione. **Perché:** è il caso standard "$k$ posizioni ordinate, ognuna riempita con uno qualsiasi di $n$ simboli, ripetizioni ammesse", che vale $n^k$.
>
> Coincide con il metodo 1 di Andrea, quindi non la ripeto. Unica aggiunta: con $n = 21$ e $k = 10$,
> $$
> D'_{21,10} = 21^{10} = 16\,679\,880\,978\,201.
> $$

---

## b) Parole di 10 lettere senza ripetizioni

> [!question] Testo
> Quante parole di 10 lettere si possono formare, senza ripetere alcuna lettera?
>
> *(Contesto del punto a): alfabeto italiano, 21 lettere differenti, di cui 5 vocali.)*

> [!sostanza] Idea chiave
> prima si sceglie **quali** 10 lettere usare (un sottoinsieme), poi **in che ordine** scriverle (una permutazione)
>
> **Conti**
>
> $${\color{#e8590c} \binom{21}{10}} \cdot {\color{#b07d12} 10!} = 21 \cdot 20 \cdots 12 = 1\,279\,935\,820\,800$$
>
> > [!legenda] Legenda
> > | | Significato |
> > |:---:|---|
> > | ${\color{#e8590c} \binom{21}{10}}$ | modi di scegliere **quali** 10 lettere usare |
> > | ${\color{#b07d12} 10!}$ | modi di **ordinare** le 10 lettere scelte |
> > | $21$ | sviluppando il prodotto: scelte per la prima lettera (tutto l'alfabeto) |
> > | $12$ | scelte per la decima lettera: $21 - 10 + 1$; i fattori sono 10 |
>
> <span class="esito ok">Esito: corretto · due metodi, stesso numero</span>

### Soluzione di Andrea

#### Metodo 1 — albero decisionale

Per questo problema è possibile costruire l'albero decisionale. Ci sono 21 scelte per la prima lettera; successivamente (non importa come venga scelta la prima lettera) ci sono 20 scelte per la seconda (poiché bisogna evitare le ripetizioni) e così via. Infine si hanno

$$
21 - 10 + 1 = 12
$$

scelte per la decima lettera. Contando le foglie dell'albero decisionale, ci sono

$$
21 \times 20 \times 19 \times \dots \times 12
$$

parole differenti.

#### Metodo 2 — prima l'insieme, poi l'ordine

Prima si scelgono le 10 lettere diverse che si vogliono usare: è possibile farlo in $\binom{21}{10}$ modi diversi. Ci sono poi $10!$ modi (permutazioni) per scrivere le 10 lettere scelte in precedenza, formando una parola. Dunque, per la regola del prodotto, il numero di parole è dato da

$$
\binom{21}{10} \times 10!
$$

### Commento e giudizio

**Giudizio: corretto.** Entrambi i metodi sono giusti e danno lo stesso numero.

**Sostanza.** Nel metodo 1 il punto delicato è proprio quello che hai scritto tra parentesi: *quali* lettere restano disponibili dipende dalle scelte precedenti, ma *quante* ne restano no. È questo che rende lecita la regola del prodotto. Il metodo 2 scompone "parola senza ripetizioni" in "insieme di 10 lettere" + "ordinamento", ed è esattamente l'identità
$$
\binom{21}{10} \cdot 10! = \frac{21!}{11!} = 21 \cdot 20 \cdots 12.
$$

**Nota di forma.** Il testo originale aveva caratteri spezzati (tipo "` e", "poich´ e"), probabilmente da un copia-incolla da PDF: li ho resi con gli accenti corretti, senza toccare il contenuto.

**Spunto.** Avere due conteggi dello stesso insieme è una *dimostrazione combinatoria* dell'identità qui sopra: è una tecnica che tornerà spesso (doppio conteggio).

> [!tip]- Soluzione di riferimento A — formale
> Sia $\Sigma$ l'alfabeto italiano, $|\Sigma| = 21$. Una parola di 10 lettere senza ripetizioni è una funzione **iniettiva** $w : \{1, \dots, 10\} \to \Sigma$ (la lettera in posizione $i$ è $w(i)$; iniettiva = nessuna lettera ripetuta). Sia $I$ l'insieme di tali funzioni.
>
> **Teorema (regola del prodotto, forma generale).** Se gli oggetti si costruiscono con $k$ scelte successive e, per ogni $j \in \{1,\dots,k\}$, il numero di opzioni alla scelta $j$ è $c_j$ **indipendentemente** dalle scelte precedenti, allora il numero di oggetti è $c_1 c_2 \cdots c_k$.
>
> *Verifica dell'ipotesi:* $\forall j \in \{1,\dots,10\}$, dopo aver fissato $w(1), \dots, w(j-1)$ (tutte distinte), i valori ammessi per $w(j)$ sono gli elementi di $\Sigma \setminus \{w(1), \dots, w(j-1)\}$, che sono esattamente $21 - (j-1)$, qualunque siano le scelte fatte. Quindi $c_j = 22 - j$.
>
> Applicando il teorema:
> $$
> |I| = \prod_{j=1}^{10} (22 - j) = 21 \cdot 20 \cdots 12 = \frac{21!}{11!} = 1\,279\,935\,820\,800.
> $$

> [!tip]- Soluzione di riferimento B — metodo canonico
> **Strumento:** disposizioni semplici. **Perché:** è il caso standard "$k$ posizioni ordinate riempite con elementi distinti scelti tra $n$", che vale $D_{n,k} = \dfrac{n!}{(n-k)!}$.
>
> Coincide con il metodo 1 di Andrea. Con $n = 21$, $k = 10$:
> $$
> D_{21,10} = \frac{21!}{11!} = 1\,279\,935\,820\,800.
> $$

---

## c) Parole di 8 lettere con prima lettera uguale all'ultima

> [!question] Testo
> Quante parole di 8 lettere si possono formare, aventi la prima lettera uguale all'ultima?

> [!sostanza] Idea chiave
> il vincolo $x_1 = x_8$ fissa l'ultima lettera → restano 7 posizioni libere
>
> **Conti**
>
> $${\color{#e8590c} 21}^{{\color{#b07d12} 7}} \cdot {\color{#2f9e44} 1} = 1\,801\,088\,541$$
>
> > [!legenda] Legenda
> > | | Significato |
> > |:---:|---|
> > | ${\color{#e8590c} 21}$ | scelte per ciascuna posizione libera |
> > | ${\color{#b07d12} 7}$ | posizioni libere: dalla 1ª alla 7ª |
> > | ${\color{#2f9e44} 1}$ | scelte per l'8ª posizione: deve essere uguale alla 1ª |
>
> <span class="esito ok">Esito: corretto</span>

### Soluzione di Andrea

Questa volta abbiamo una parola che possiamo vedere con lo stesso schema delle variabili del punto a), cioè $x_1, \dots, x_8$, dove possiamo tradurre la seconda parte della richiesta come un vincolo

$$
x_1 = x_8,
$$

per cui le parole diventano $x_1, x_2, \dots, x_9, x_1$. Allora è chiaro che basta togliere un grado di libertà, e arriviamo alla soluzione:

$$
21^7.
$$

### Commento e giudizio

**Giudizio: corretto.** Idea giusta e risultato giusto.

**Sostanza.** Tradurre "prima = ultima" nel vincolo $x_1 = x_8$ e osservare che $x_8$ non è più una scelta libera è esattamente il punto. "Togliere un grado di libertà" è il modo intuitivo di dire che le parole valide sono in corrispondenza biunivoca con le parole di 7 lettere libere $(x_1, \dots, x_7)$.

**Spunto.** Il "grado di libertà" in combinatoria si rende rigoroso con una **biiezione**: trovi una mappa invertibile tra l'insieme che vuoi contare e uno che sai già contare (vedi soluzione A).

> [!tip]- Soluzione di riferimento A — formale
> Sia $\Sigma$ l'alfabeto italiano, $|\Sigma| = 21$, e sia
> $$
> W = \{ (w_1, \dots, w_8) \in \Sigma^8 : w_1 = w_8 \}.
> $$
> Definiamo $\varphi : W \to \Sigma^7$, $\varphi(w_1, \dots, w_8) = (w_1, \dots, w_7)$ (si dimentica l'ultima lettera) e $\psi : \Sigma^7 \to W$, $\psi(y_1, \dots, y_7) = (y_1, \dots, y_7, y_1)$.
>
> - $\psi$ è ben definita: la sequenza prodotta ha prima e ultima lettera uguali, quindi sta in $W$.
> - $\varphi \circ \psi = \mathrm{id}_{\Sigma^7}$: evidente.
> - $\psi \circ \varphi = \mathrm{id}_W$: per $w \in W$ si ha $\psi(\varphi(w)) = (w_1, \dots, w_7, w_1) = (w_1, \dots, w_7, w_8)$ perché $w_1 = w_8$.
>
> Quindi $\varphi$ è una biiezione e $|W| = |\Sigma^7|$. Per il teorema sulla cardinalità del prodotto cartesiano (insiemi finiti):
> $$
> |W| = 21^7 = 1\,801\,088\,541.
> $$

> [!tip]- Soluzione di riferimento B — metodo canonico
> **Strumento:** regola del prodotto, posizione per posizione. **Perché:** è il modo più rapido quando un vincolo *fissa* una posizione in funzione di un'altra.
>
> | Posizione | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
> |---|---|---|---|---|---|---|---|---|
> | Scelte | 21 | 21 | 21 | 21 | 21 | 21 | 21 | 1 (= la prima) |
>
> $$
> 21^7 \cdot 1 = 1\,801\,088\,541.
> $$
> È la stessa idea di Andrea; la tabella rende visibile il "grado di libertà" tolto.

---

## d) Parole di 8 lettere con esattamente una vocale

> [!question] Testo
> Quante parole di 8 lettere si possono formare, aventi esattamente una vocale?

> [!sostanza] Idea chiave
> posizione della vocale × quale vocale × consonanti nelle altre posizioni
>
> **Conti**
>
> $${\color{#e8590c} \binom{8}{1}} \cdot {\color{#b07d12} 5} \cdot {\color{#2f9e44} 16}^{{\color{#ae3ec9} 7}} = 8 \cdot 5 \cdot 16^{7} = 10\,737\,418\,240$$
>
> > [!legenda] Legenda
> > | | Significato |
> > |:---:|---|
> > | ${\color{#e8590c} \binom{8}{1}}$ | modi di scegliere **quale** delle 8 posizioni ospita la vocale ($= 8$) |
> > | ${\color{#b07d12} 5}$ | vocali tra cui scegliere |
> > | ${\color{#2f9e44} 16}$ | consonanti: $21 - 5$ |
> > | ${\color{#ae3ec9} 7}$ | posizioni rimanenti, tutte consonanti |
>
> <span class="esito ok">Esito: corretto</span>

### Soluzione di Andrea

#### Metodo 1 — scelte successive

Si può scegliere in 8 modi in quale delle 8 lettere è una vocale; per ognuna di queste otto vocali ho 5 possibili vocali che posso usare. Queste condizioni soddisfano il vincolo. Per completare la parola ora devo scegliere 7 lettere tra $21 - 5$ (le vocali), per cui la soluzione è:

$$
8 \cdot 5 \cdot 16^7
$$

#### Metodo 2 — partizione per posizione della vocale

Sia $S$ l'insieme di tutte le parole di lunghezza 8 che contengono esattamente una vocale, e sia $S_i \subset S$ l'insieme di tutte le parole di lunghezza 8 che contengono esattamente una vocale nella posizione $i$. Allora

$$
S = S_1 \cup S_2 \cup \dots \cup S_8,
$$

e gli insiemi $S_i$ sono a due a due disgiunti. Perciò

$$
|S| = |S_1| + |S_2| + \dots + |S_8|.
$$

Inoltre, usando la regola del prodotto è facile vedere che, per tutte le $i$, $|S_i| = 5 \times 16^7$, perché ci sono 5 scelte per la vocale nella posizione $i$ e $21 - 5 = 16$ scelte per la lettera in tutte le altre posizioni. Di conseguenza

$$
|S| = 8 \times 5 \times 16^7.
$$

### Commento e giudizio

**Giudizio: corretto.** Entrambi i metodi sono giusti.

**Sostanza.** Il metodo 1 è il conteggio canonico: posizione della vocale, quale vocale, consonanti nelle altre 7 posizioni (con ripetizione, da cui $16^7$). Il metodo 2 è la versione più rigorosa: rende esplicito che i casi "vocale in posizione $i$" sono disgiunti e coprono tutto, quindi si sommano. Il fattore 8 del metodo 1 *è* quella somma di 8 termini uguali.

**Nota di forma.** Nel testo originale del metodo 2 compariva "167": l'esponente si è perso nel copia-incolla (da PDF). L'ho reso come $16^7$, coerente con la frase "16 scelte per la lettera in tutte le altre posizioni". Ho anche corretto gli accenti spezzati ("perch´ e", "voca le").

> [!tip]- Soluzione di riferimento A — formale
> Sia $\Sigma$ l'alfabeto italiano, $|\Sigma| = 21$, sia $V \subset \Sigma$ l'insieme delle vocali, $|V| = 5$, e sia $C = \Sigma \setminus V$ l'insieme delle consonanti, $|C| = 16$. Sia
> $$
> S = \{ w \in \Sigma^8 : |\{ i \in \{1,\dots,8\} : w_i \in V \}| = 1 \}.
> $$
> Per $i \in \{1, \dots, 8\}$ sia $S_i = \{ w \in S : w_i \in V \}$.
>
> - **Copertura:** $\forall w \in S$ esiste una posizione $i$ con $w_i \in V$, quindi $w \in S_i$.
> - **Disgiunzione:** se $w \in S_i \cap S_j$ con $i \neq j$, allora $w$ ha vocali in due posizioni, contro $w \in S$.
>
> Per la **regola della somma** (unione finita di insiemi a due a due disgiunti), $|S| = \sum_{i=1}^{8} |S_i|$.
>
> Per ogni $i$, $S_i = C^{i-1} \times V \times C^{8-i}$ (a meno dell'ordine dei fattori), quindi per la cardinalità del prodotto cartesiano $|S_i| = 5 \cdot 16^7$, indipendente da $i$. Dunque
> $$
> |S| = 8 \cdot 5 \cdot 16^7 = 10\,737\,418\,240.
> $$

> [!tip]- Soluzione di riferimento B — metodo canonico
> **Strumento:** regola del prodotto con scelta delle posizioni speciali tramite coefficiente binomiale. **Perché:** "esattamente $k$ elementi di un tipo" si conta sempre come $\binom{n}{k} \cdot (\text{scelte speciali})^k \cdot (\text{scelte normali})^{n-k}$.
>
> Coincide con il metodo 1 di Andrea, con $\binom{8}{1} = 8$:
> $$
> \binom{8}{1} \cdot 5^1 \cdot 16^7 = 10\,737\,418\,240.
> $$
> Scritto così si generalizza subito a "esattamente $k$ vocali": $\binom{8}{k} 5^k 16^{8-k}$. È la stessa forma che serve in [[#2. Conteggio password Combinazioni di caratteri che soddisfano dei vincoli|esercizio 2]].

---

# 2. Conteggio password: Combinazioni di caratteri che soddisfano dei vincoli

> [!question] Testo
> Una password è formata da una sequenza di cifre $0, \dots, 9$ e/o di lettere $a, b, c, \dots, x, y, z$ (26 lettere).
> Conta le password che soddisfano questi requisiti:
> a) essere lunga esattamente 8 caratteri;
> b) contenere almeno una cifra e non più di 3.

> [!sostanza] Idea chiave
> dividere in "esattamente 1, 2, 3 cifre" (somma tra i casi), poi regola del prodotto dentro ogni caso
>
> **Conti**
>
> $$\sum_{{\color{#e03131} k}=1}^{3} {\color{#e8590c} \binom{8}{k}} \cdot {\color{#b07d12} 10}^{{\color{#e03131} k}} \cdot {\color{#2f9e44} 26}^{8-{\color{#e03131} k}} = 2\,172\,866\,042\,880$$
>
> > [!legenda] Legenda
> > | | Significato |
> > |:---:|---|
> > | ${\color{#e03131} k}$ | numero di cifre nella password: un caso per $k = 1, 2, 3$; i casi sono disgiunti → **si sommano** |
> > | ${\color{#e8590c} \binom{8}{k}}$ | modi di scegliere **quali** posizioni contengono le cifre |
> > | ${\color{#b07d12} 10}^k$ | cifre da mettere in quelle $k$ posizioni |
> > | ${\color{#2f9e44} 26}^{8-k}$ | lettere nelle altre $8 - k$ posizioni |
>
> **Il tuo errore:** dentro ogni caso i tre fattori vanno moltiplicati, non sommati
>
> <span class="esito errore">Esito: idea giusta, errore concettuale</span>

## Soluzione di Andrea

### Analisi dei vincoli

In questo esercizio di conteggio il primo vincolo è facilmente trasferibile in conteggio, poiché indipendente dall'altro vincolo e di facile interpretazione. Abbiamo 8 caratteri possibili tra 26.

Di questi 8 deve esserci almeno una cifra e non più di 3: conteggio che deve essere scomposto. Per scomporlo correttamente è utile pensare insiemisticamente:

$$
\begin{aligned}
P &= \{\text{password di 8 caratteri con almeno una cifra e non più di 3}\} \\
  &= \{\text{password di 8 caratteri con esattamente una cifra}\} \\
  &\quad \cup \{\text{password di 8 caratteri con esattamente due cifre}\} \\
  &\quad \cup \{\text{password di 8 caratteri con esattamente tre cifre}\} \\
  &= P_1 \cup P_2 \cup P_3,
\end{aligned}
$$

dove tutti i $P_i$ sono disgiunti, e quindi nel calcolo della cardinalità di $P$ vale

$$
|P| = |P_1| + |P_2| + |P_3|.
$$

E ogni $P_i$ non è più scomponibile in insiemi più naturalmente contabili (gli insiemi con condizioni esatte e formati da rami unici dell'albero decisionale sono i più naturali per il conteggio).

Per contare ogni $P_i$ traduciamo allora tutti i suoi vincoli (dal più stringente al meno stringente) in combinazioni.

### Conteggio di $P_1$

- Scegliamo uno degli 8 caratteri da assegnare come cifra in $\binom{8}{1}$ combinazioni.
- Scegliamo una delle 10 possibili cifre in $10$ modi.
- Scegliamo gli altri 7 caratteri tra tutte le lettere dell'alfabeto in $26^7$ modi.

Da cui $|P_1| = \binom{8}{1} + 10 + 26^7$.[^2-e2]

### Conteggio di $P_2$

- Scegliamo due degli 8 caratteri da assegnare come cifra in $\binom{8}{2}$ combinazioni.
- Scegliamo una delle 10 possibili cifre per 2 cifre in $10^2$ modi.
- Scegliamo gli altri 6 caratteri tra tutte le lettere dell'alfabeto in $26^6$ modi.

Da cui $|P_2| = \binom{8}{2} + 10^2 + 26^6$.

### Conteggio di $P_3$

- Scegliamo tre degli 8 caratteri da assegnare come cifra in $\binom{8}{3}$ combinazioni.
- Scegliamo una delle 10 possibili cifre per 3 cifre in $10^3$ modi.
- Scegliamo gli altri 5 caratteri tra tutte le lettere dell'alfabeto in $26^5$ modi.

Da cui $|P_3| = \binom{8}{3} + 10^3 + 26^5$.

### Totale

$$
\begin{aligned}
|P| &= |P_1| + |P_2| + |P_3| \\
    &= \binom{8}{1} + 10 + 26^7 + \binom{8}{2} + 10^2 + 26^6 + \binom{8}{3} + 10^3 + 26^5 \\
    &= \dots
\end{aligned}
$$

## Commento e giudizio

**Giudizio: idea giusta, errore concettuale.** La scomposizione in casi è impostata benissimo, ma dentro ogni caso le scelte vengono **sommate** invece che **moltiplicate**, e il risultato finale è sbagliato.

**Sostanza.** La parte difficile dell'esercizio è il vincolo "almeno 1 e al più 3 cifre", e tu la risolvi nel modo giusto: partizioni $P$ in $P_1, P_2, P_3$ disgiunti (quindi regola della somma tra i casi), e dentro ogni caso descrivi correttamente le tre scelte (posizioni delle cifre, quali cifre, quali lettere). Anche i singoli fattori $\binom{8}{k}$, $10^k$, $26^{8-k}$ sono tutti giusti.

**Errori concettuali.**

[^2-e2]: **Somma al posto del prodotto.** Le tre scelte descritte sono *successive* e *indipendenti*: ogni scelta delle posizioni si combina con ogni scelta delle cifre e con ogni scelta delle lettere. Va quindi applicata la **regola del prodotto**, non quella della somma. La regola della somma si usa solo *tra* i casi disgiunti $P_1, P_2, P_3$, ed è proprio quella che hai usato correttamente nel passo successivo. Lo stesso errore compare in $|P_2|$, $|P_3|$ e nel totale. **Conseguenza:** la tua espressione vale $8\,352\,608\,530$, mentre il valore giusto è $2\,172\,866\,042\,880$ (circa 260 volte di più). Visto che negli esercizi 1a–1d usi la regola del prodotto senza problemi, potrebbe anche essere una distrazione ripetuta; resta il fatto che qui la formula scritta applica la regola sbagliata, e il risultato cambia.

**Incompleto il calcolo finale:** il totale si ferma a "$= \dots$". Non è un problema concettuale, ma conviene sempre arrivare al numero: un ordine di grandezza assurdo è il modo più rapido per accorgersi di un errore.

**Spunto.** Un controllo veloce per distinguere somma e prodotto: chiediti "*ogni* scelta del primo tipo si abbina con *ogni* scelta del secondo?" Se sì, prodotto. "Le possibilità sono alternative che si escludono?" Se sì, somma.

> [!tip]- Soluzione di riferimento A — formale
> Sia $D = \{0, \dots, 9\}$ l'insieme delle cifre ($|D| = 10$) e $L = \{a, \dots, z\}$ l'insieme delle lettere ($|L| = 26$), con $D \cap L = \emptyset$; sia $\Sigma = D \cup L$, $|\Sigma| = 36$.
> Per $w = (w_1, \dots, w_8) \in \Sigma^8$ sia $d(w) = |\{ i \in \{1,\dots,8\} : w_i \in D \}|$ il numero di cifre di $w$. L'insieme da contare è
> $$
> P = \{ w \in \Sigma^8 : 1 \le d(w) \le 3 \}.
> $$
>
> **Partizione.** Per $k \in \{1, 2, 3\}$ sia $P_k = \{ w \in \Sigma^8 : d(w) = k \}$. Poiché $d(w)$ è un solo numero, i $P_k$ sono a due a due disgiunti, e $P = P_1 \cup P_2 \cup P_3$. Per la regola della somma, $|P| = |P_1| + |P_2| + |P_3|$.
>
> **Conteggio di $P_k$.** Ogni $w \in P_k$ è determinato univocamente dalla terna
> - $I = \{ i : w_i \in D \}$, sottoinsieme di $\{1, \dots, 8\}$ con $|I| = k$;
> - $f : I \to D$, le cifre nelle posizioni di $I$;
> - $g : \{1,\dots,8\} \setminus I \to L$, le lettere nelle altre posizioni;
>
> e ogni terna di questo tipo dà una password di $P_k$: è una biiezione. Le scelte possibili sono $\binom{8}{k}$ per $I$, $10^k$ per $f$ e $26^{8-k}$ per $g$, e il loro numero non dipende dalle scelte precedenti. Per la **regola del prodotto**:
> $$
> |P_k| = \binom{8}{k} \, 10^k \, 26^{8-k}.
> $$
>
> **Totale.**
> $$
> \begin{aligned}
> |P| &= \binom{8}{1} 10 \cdot 26^7 + \binom{8}{2} 10^2 \cdot 26^6 + \binom{8}{3} 10^3 \cdot 26^5 \\
>     &= 642\,544\,814\,080 + 864\,964\,172\,800 + 665\,357\,056\,000 \\
>     &= 2\,172\,866\,042\,880.
> \end{aligned}
> $$

> [!tip]- Soluzione di riferimento B — metodo canonico
> **Strumento:** somma sui casi "esattamente $k$ cifre", ognuno contato con $\binom{n}{k} \cdot (\text{scelte speciali})^k \cdot (\text{scelte normali})^{n-k}$. **Perché:** è la forma standard per vincoli del tipo "tra $a$ e $b$ elementi di un tipo"; il complementare qui non conviene, perché escluderebbe 0 cifre *e* da 4 a 8 cifre (6 casi invece di 3).
>
> ```mermaid
> flowchart TD
>     P["Password di 8 caratteri con 1-3 cifre"] --> P1["esattamente 1 cifra"]
>     P --> P2["esattamente 2 cifre"]
>     P --> P3["esattamente 3 cifre"]
>     P1 --> C1["C(8,1) * 10 * 26^7"]
>     P2 --> C2["C(8,2) * 10^2 * 26^6"]
>     P3 --> C3["C(8,3) * 10^3 * 26^5"]
> ```
>
> | $k$ | posizioni $\binom{8}{k}$ | cifre $10^k$ | lettere $26^{8-k}$ | $\lvert P_k \rvert$ |
> |---|---|---|---|---|
> | 1 | 8 | 10 | $26^7$ | $642\,544\,814\,080$ |
> | 2 | 28 | 100 | $26^6$ | $864\,964\,172\,800$ |
> | 3 | 56 | 1000 | $26^5$ | $665\,357\,056\,000$ |
>
> $$
> |P| = \sum_{k=1}^{3} \binom{8}{k} 10^k 26^{8-k} = 2\,172\,866\,042\,880.
> $$

## Collegamenti
- Teoria: [[Coefficiente Binomiale]]
- Esercizi vicini: [[Conteggi sulle sedie]], [[Conteggio delle biglie (identiche) nelle scatole]]
