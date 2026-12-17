---
materia: Matematica Discreta
argomento: Calcolo combinatorio
tipologia: conteggio per scelte successive
data: 2026-12-13
esito: corretto
cssclasses: [esercizio]
tags: [esercizio, combinatoria, disposizioni-semplici, coefficiente-binomiale]
---

> [!question] Testo
> Sono presenti 5 sedie in fila e 3 persone. In quanti modi diversi è possibile collocare le persone sulle sedie?

> [!sostanza] Idea chiave
> quali sedie occupare (sottoinsieme, senza ordine) × come disporre le persone su quelle sedie (permutazione)
>
> **Conti**
>
> $${\color{#e8590c} \binom{5}{3}} \cdot {\color{#b07d12} 3!} = 5 \cdot 4 \cdot 3 = 60$$
>
> > [!legenda] Legenda
> > | | Significato |
> > |:---:|---|
> > | ${\color{#e8590c} \binom{5}{3}}$ | modi di scegliere **quali** 3 sedie su 5 sono occupate |
> > | ${\color{#b07d12} 3!}$ | modi di disporre le 3 persone sulle sedie scelte |
> > | $5 \cdot 4 \cdot 3$ | sviluppando: lo stesso conteggio fatto persona per persona (ognuna, a turno, sceglie una sedia libera) |
>
> <span class="esito ok">Esito: corretto · manca solo il passo finale (moltiplicare e arrivare a 60)</span>

## Soluzione di Andrea

### Riformulazione

Osserviamo che la consegna richiede di combinare persone e sedie, e che proprio questa può quindi essere riformulata in: *quanti modi ci sono per avere le sedie occupate?*

Al che estraiamo una nuova informazione: ci sono due insiemi da contare, le sedie occupate e le sedie non occupate. Chiaramente tra i due insiemi c'è una differenza: le sedie occupate sono distinguibili tra loro, mentre le sedie non occupate sono indistinguibili tra loro. Allora per le sedie occupate è necessario che venga contato l'ordine (un esempio: se Mario, Marco ed Ettore si siedono sulle 3 sedie disposte in fila abbiamo una combinazione che è diversa dalla combinazione in cui si siedono Ettore, Marco e Mario).

### Conteggio delle persone sedute

Per contare le combinazioni iniziamo quindi a scegliere le permutazioni delle 3 persone sedute, cioè

$$
3!
$$

In questo modo l'insieme ordinato è stato contato.

### Conteggio delle sedie occupate

Ora per finire le combinazioni dobbiamo però contare quante sedie sono occupate e quante no: conteggio che è non ordinato, perciò prendiamo

$$
\binom{5}{3}
$$

(numero di sottoinsiemi di 3 elementi da un insieme di 5).

## Commento e giudizio

**Giudizio: corretto.** La scomposizione "quali sedie sono occupate" × "come si dispongono le persone su quelle sedie" è giusta e porta a $\binom{5}{3} \cdot 3! = 60$.

**Sostanza.** L'idea è dividere la configurazione in due scelte indipendenti: un *sottoinsieme* di 3 sedie su 5 (non ordinato) e una *permutazione* delle 3 persone su quelle sedie (ordinata). Ogni coppia di scelte dà una sistemazione diversa e ogni sistemazione nasce da una sola coppia, quindi il conteggio regge.

**Cosa manca.** L'ultimo passo non è scritto: i due fattori vanno moltiplicati (regola del prodotto) e il risultato è $\binom{5}{3} \cdot 3! = 10 \cdot 6 = 60$. È un passaggio ovvio a partire da quello che hai scritto, quindi non pesa sul giudizio; conviene però chiudere sempre con il numero.

**Spunto.**
- Il motivo vero per cui conta l'ordine è che **le persone** sono distinte: anche le sedie sono tutte distinguibili (hanno una posizione nella fila); quello che è indistinguibile è il "vuoto" lasciato su una sedia.
- C'è una strada più corta: far scegliere la sedia alle persone una alla volta, $5 \cdot 4 \cdot 3 = 60$ (vedi soluzione B). Il tuo metodo è comunque prezioso, perché mostra perché $D_{n,k} = \binom{n}{k} \cdot k!$.
- Terminologia: in combinatoria "combinazione" indica di solito una scelta *senza* ordine; le sistemazioni ordinate si chiamano *disposizioni*.

> [!tip]- Soluzione di riferimento A — formale
> Sia $X = \{p_1, p_2, p_3\}$ l'insieme delle persone e $Y = \{1, 2, 3, 4, 5\}$ l'insieme delle sedie (numerate secondo la posizione nella fila). Una sistemazione è una funzione **iniettiva** $f : X \to Y$ ($f(p)$ = sedia della persona $p$; iniettiva = due persone non condividono una sedia). Sia $\mathrm{Inj}(X, Y)$ l'insieme di tali funzioni.
>
> **Biiezione con (sottoinsieme, permutazione).** Ad ogni $f$ associamo la coppia $(f(X), \bar f)$, dove $f(X) \subseteq Y$ è l'insieme delle sedie occupate, con $|f(X)| = 3$ perché $f$ è iniettiva, e $\bar f : X \to f(X)$ è $f$ con codominio ristretto, che è una biiezione. Viceversa ogni coppia $(S, g)$ con $S \subseteq Y$, $|S| = 3$, e $g : X \to S$ biiettiva definisce un'unica $f$ iniettiva. Quindi
> $$
> |\mathrm{Inj}(X, Y)| = \#\{S \subseteq Y : |S| = 3\} \cdot \#\{\text{biiezioni } X \to S\} = \binom{5}{3} \cdot 3!,
> $$
> dove il prodotto è lecito perché il numero di biiezioni $X \to S$ è $3!$ per **ogni** $S$ (regola del prodotto).
> $$
> \binom{5}{3} \cdot 3! = 10 \cdot 6 = 60.
> $$

> [!tip]- Soluzione di riferimento B — metodo canonico
> **Strumento:** disposizioni semplici. **Perché:** "$k$ oggetti distinti in $n$ posti distinti, al più uno per posto" è esattamente $D_{n,k} = \dfrac{n!}{(n-k)!}$; non serve passare per i sottoinsiemi.
>
> Le persone si siedono una alla volta: la prima ha 5 sedie libere, la seconda 4, la terza 3. Il numero di opzioni non dipende da quali sedie sono state prese prima, quindi per la regola del prodotto
> $$
> D_{5,3} = 5 \cdot 4 \cdot 3 = \frac{5!}{2!} = 60.
> $$

## Collegamenti
- Teoria: [[Coefficiente Binomiale]]
- Esercizi vicini: [[Conteggi di sequenze di caratteri]] (1b: stessa identità $D_{n,k} = \binom{n}{k} k!$)
