---
materia: Matematica Discreta
argomento: Calcolo combinatorio
tipologia: soluzioni intere di un'equazione con vincoli (stelle e barre)
data: 2026-12-13
esito: corretto
cssclasses: [esercizio]
tags: [esercizio, combinatoria, stelle-e-barre, complementare]
---

> [!question] Testo
> In quanti modi diversi è possibile inserire 20 biglie uguali tra loro in 3 scatole numerate, volendo inserire almeno due biglie nella prima scatola e non più di 10 nella terza?

> [!sostanza] Idea chiave
> traslare $a' = a - 2$, contare con stelle e barre, togliere col complementare i casi $c \ge 11$
>
> **Conti**
>
> $${\color{#e8590c} \binom{20}{2}} - {\color{#e03131} \binom{9}{2}} = 190 - 36 = 154$$
>
> > [!legenda] Legenda
> > | | Significato |
> > |:---:|---|
> > | ${\color{#e8590c} \binom{20}{2}}$ | tutte le soluzioni di $a' + b + c = 18$: 18 stelle + 2 barre = 20 posti, si scelgono i 2 delle barre |
> > | ${\color{#e03131} \binom{9}{2}}$ | casi da togliere ($c \ge 11$): con $c' = c - 11$ resta $a' + b + c' = 7$, cioè 7 stelle + 2 barre = 9 posti |
>
> <span class="esito ok">Esito: corretto</span>

## Soluzione di Andrea

### Impostazione

Chiamiamo $A, B, C$ le tre scatole e $a, b, c$ il numero di biglie presenti nelle tre scatole. Esplicitiamo i vincoli della consegna:

$$
\begin{aligned}
&1)\quad a + b + c = 20 \\
&2)\quad a \ge 2 \\
&3)\quad 0 \le c \le 10 \\
&4)\quad b \ge 0
\end{aligned}
$$

### Metodo 1 — albero decisionale

Il vincolo 1) può essere riscritto così: $b = 20 - a - c$, da cui deduciamo che $b$ è univocamente determinata da $a$ e $b$, e quindi l'esercizio è in 2 variabili.

Per soddisfare il vincolo 2) ci sono 19 valori di $a$; per soddisfare il vincolo 3) ci sono a priori 11 valori di $c$, ma alcuni valori di $a$ e $c$ rompono il vincolo 1). Per cui scomponiamo il problema in rami dell'albero decisionale e poi mettiamo insieme le combinazioni.

- $a \le 10$: tutti i valori di $c$ con il vincolo 3) soddisfano il vincolo 1), per cui $a$ ha a disposizione 9 valori e $c$ 11: abbiamo $9 \cdot 11 = 99$ casi possibili.

| Caso | Vincolo su $c$ | Casi |
|---|---|---|
| $a = 11$ | $c \le 9$ | 10 |
| $a = 11$ | $c \le 8$ | 9 |
| $a = 11$ | $c \le 7$ | 8 |
| $a = 11$ | $c \le 6$ | 7 |
| $a = 11$ | $c \le 5$ | 6 |
| $a = 11$ | $c \le 4$ | 5 |
| $a = 11$ | $c \le 3$ | 4 |
| $a = 11$ | $c \le 2$ | 3 |
| $a = 11$ | $c \le 1$ | 2 |
| $a = 11$ | $c = 0$ | 1 |

Per cui il conteggio totale è:

$$
99 + 10 + 9 + 8 + 7 + 6 + 5 + 4 + 3 + 2 + 1 = 154
$$

### Metodo 2 — stelle e barre

Consideriamo allo stesso modo il problema, quindi abbiamo gli stessi vincoli 1)–4). Questa volta però consideriamo le scatole e le biglie come 22 oggetti totali: 20 sono *stars* e gli altri 2 sono *bars*. A seconda di dove si trovano le bars rispetto alle stars si contano quante biglie stanno in ogni scatola, e contando tutte le posizioni in cui le bars si possono disporre tra i 22 oggetti totali abbiamo il numero di combinazioni che cerchiamo. Vediamo di tradurre i vincoli in questo problema.

**Primo cambio di variabile.** Poniamo $a' = a - 2$, per cui il vincolo su $a$ si trasporta su $a'$ così: $a' \ge 0$. Abbiamo ora 20 oggetti totali nel nuovo problema, di cui 2 sono bars.

**Casi senza il vincolo 3).** Contiamo quanti sono i casi possibili avendo solo:

$$
\begin{aligned}
&5)\quad a' + b + c = 18 \\
&6)\quad a' \ge 0 \\
&7)\quad b \ge 0 \\
&8)\quad c \ge 0
\end{aligned}
$$

Ora possiamo contare quanti sottoinsiemi di due bars ci sono in 20 possibili posizioni:

$$
\binom{20}{2} = 190
$$

**Casi complementari.** Contiamo quanti sono i casi con il vincolo opposto al 3), cioè il caso complementare:

$$
\begin{aligned}
&9)\quad a' + b + c = 18 \\
&10)\quad a' \ge 0 \\
&11)\quad c \ge 11 \\
&12)\quad b \ge 0
\end{aligned}
$$

Questo si conta abbastanza facilmente, poiché possiamo di nuovo cambiare variabile: $c' = c - 11$. Da cui il problema si semplifica in:

$$
\begin{aligned}
&13)\quad a' + b + c' = 7 \\
&14)\quad a' \ge 0 \\
&15)\quad c' \ge 0 \\
&16)\quad b \ge 0
\end{aligned}
$$

E di nuovo possiamo contare quanti sottoinsiemi di due bars ci sono in 7 possibili posizioni:

$$
\binom{7}{2} = 36
$$

**Totale.**

$$
190 - 36 = 154
$$

## Commento e giudizio

**Giudizio: corretto.** Due metodi indipendenti, entrambi impostati correttamente, che arrivano allo stesso risultato $154$.

**Sostanza.**
- *Metodo 1:* l'osservazione chiave è che $b$ è determinata da $a$ e $c$, quindi si contano le coppie $(a, c)$ con $b = 20 - a - c \ge 0$. Spezzare in $a \le 10$ (dove il vincolo $c \le 10$ è l'unico che conta) e $a \ge 11$ (dove conta $c \le 20 - a$) è esattamente il punto in cui cambia il vincolo attivo.
- *Metodo 2:* è il metodo canonico: cambio di variabile per il vincolo inferiore, stelle e barre senza vincolo superiore, complementare per togliere i casi $c \ge 11$. Tutto giusto.
- Il fatto che due metodi diversi diano lo stesso numero è un ottimo controllo.

<iframe src="https://www.desmos.com/calculator/kyyl0mynct?embed" width="100%" height="400" style="border:0"></iframe>

Ogni punto arancione è una distribuzione $(a, b, c)$, con $b = 20 - a - c$; $N$ conta i punti ($N = 154$ con i dati dell'esercizio). Prova a muovere lo slider $M$ (massimo nella scatola 3): con $M = 20$ il vincolo su $c$ sparisce. Muovi anche $m$ (minimo nella scatola 1): con $m = 0$ e $M = 20$ ottieni $N = \binom{22}{2} = 231$, il caso senza vincoli.

> [!tip]- Soluzione di riferimento A — formale
> Sia
> $$
> N = \left| \{ (a, b, c) \in \mathbb{Z}^3 : a + b + c = 20,\ a \ge 2,\ b \ge 0,\ 0 \le c \le 10 \} \right|
> $$
> il numero di distribuzioni ($a, b, c$ = biglie nelle scatole 1, 2, 3; le biglie sono identiche, quindi una distribuzione è determinata dalla terna).
>
> **Riduzione a due variabili.** La mappa $(a, b, c) \mapsto (a, c)$ è una biiezione tra l'insieme sopra e
> $$
> T = \{ (a, c) \in \mathbb{Z}^2 : a \ge 2,\ 0 \le c \le 10,\ a + c \le 20 \},
> $$
> con inversa $(a, c) \mapsto (a, 20 - a - c, c)$ (la condizione $b \ge 0$ diventa $a + c \le 20$). Inoltre $a \le 20$ perché $c \ge 0$.
>
> **Conteggio per righe.** Fissato $a \in \{2, \dots, 20\}$, i valori ammessi di $c$ sono $0 \le c \le \min(10,\ 20 - a)$, cioè $\min(10, 20 - a) + 1$ valori:
> $$
> \begin{aligned}
> N = |T| &= \sum_{a=2}^{20} \big( \min(10, 20 - a) + 1 \big) \\
>   &= \sum_{a=2}^{10} 11 + \sum_{a=11}^{20} (21 - a) \\
>   &= 9 \cdot 11 + (10 + 9 + \dots + 1) \\
>   &= 99 + 55 = 154.
> \end{aligned}
> $$
> (Per $a \le 10$ si ha $20 - a \ge 10$, quindi il minimo è 10; per $a \ge 11$ il minimo è $20 - a$.)

> [!tip]- Soluzione di riferimento B — metodo canonico
> **Strumento:** stelle e barre con cambio di variabile e complementare. **Perché:** è il metodo standard per "oggetti identici in contenitori distinti": i vincoli inferiori si eliminano traslando, quelli superiori si tolgono col complementare. Non richiede di enumerare casi, quindi scala a numeri grandi.
>
> **Lemma (stelle e barre).** Per $n, k \in \mathbb{N}$, $k \ge 1$, il numero di soluzioni $(x_1, \dots, x_k) \in \mathbb{N}^k$ di $x_1 + \dots + x_k = n$ è $\binom{n + k - 1}{k - 1}$ ($n$ stelle e $k - 1$ barre in fila: si scelgono le posizioni delle barre).
>
> ```mermaid
> flowchart TD
>     O["a+b+c=20, a>=2, c<=10"] -->|"a' = a-2"| S["a'+b+c=18, tutti >= 0"]
>     S --> T["Tutti: C(20,2) = 190"]
>     S --> B["Cattivi c >= 11: c' = c-11"]
>     B --> B2["a'+b+c'=7: C(9,2) = 36"]
>     T --> R["190 - 36 = 154"]
>     B2 --> R
> ```
>
> 1. $a' = a - 2 \ge 0$: l'equazione diventa $a' + b + c = 18$ con $a', b, c \ge 0$ e $c \le 10$.
> 2. Senza il vincolo $c \le 10$: $\binom{18 + 2}{2} = \binom{20}{2} = 190$.
> 3. Casi da togliere, $c \ge 11$: con $c' = c - 11 \ge 0$ si ha $a' + b + c' = 7$, quindi $\binom{7 + 2}{2} = \binom{9}{2} = 36$.
> 4. Risultato:
> $$
> N = 190 - 36 = 154.
> $$
>
> Coincide con il metodo 2 di Andrea.

## Collegamenti
- Teoria: [[Coefficiente Binomiale]] (sezione "Metodo Bars and Stars")
- Esercizi vicini: [[Conteggi di sequenze di caratteri]], [[Conteggi sulle sedie]]
