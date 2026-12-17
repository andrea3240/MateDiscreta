---
tags: [schemi, esercizi]
---

# Schemi per tipologia di esercizio

Convenzione del vault: gli esercizi stanno nelle note di Andrea in `Calcolo Combinatorio/ESERCIZI/`, **più esercizi per nota** (raggruppati per tema). La skill si applica *dentro* quelle note, senza crearne di nuove.

File di riferimento per la skill `trascrizione-esercizi`: ogni esercizio trascritto segue lo schema della sua tipologia. Le tipologie sono classificate per **struttura della soluzione**, non per argomento.

---

## T1 — Conteggio per scelte successive

**Quando:** l'oggetto da contare si costruisce con una sequenza di scelte (lettere di una parola, persone che si siedono, ...) e il numero di opzioni a ogni passo non dipende da *quali* scelte sono state fatte prima.

**Passi tipici della soluzione**
1. Modellare l'oggetto come sequenza ordinata (elemento di un prodotto cartesiano o funzione $\{1,\dots,k\} \to A$).
2. Tradurre i vincoli: ripetizioni ammesse? posizioni vincolate (es. $x_1 = x_8$)?
3. Contare le opzioni a ogni passo e verificare che il loro *numero* non dipenda dalle scelte precedenti.
4. Applicare la regola del prodotto; dare forma chiusa e valore numerico.

**Strumenti Obsidian:** `aligned` per le catene di prodotti, `\underbrace` per evidenziare i fattori, tabella "posizione → numero di scelte" se le posizioni sono diverse tra loro.

**Metodo canonico:** regola del prodotto; formule delle disposizioni con ripetizione ($n^k$) e semplici ($n!/(n-k)!$).

**Esercizi nel vault:** `Conteggi di sequenze di caratteri` (1a–1d), `Conteggi sulle sedie`.

---

## T2 — Conteggio per partizione in casi disgiunti

**Quando:** un vincolo del tipo "almeno / al più / esattamente" rende il conteggio diretto scomodo, ma l'insieme si spezza in casi ognuno dei quali è un conteggio T1.

**Passi tipici della soluzione**
1. Definire l'insieme $S$ da contare.
2. Partizionarlo in $S_1, \dots, S_m$: verificare che i casi siano **disgiunti** e che **coprano** tutto $S$.
3. Contare ogni $S_i$ con lo schema T1 (regola del prodotto).
4. Sommare (regola della somma); dare forma chiusa e valore numerico.
5. Facoltativo: confrontare con il conteggio per complementare, se è più breve.

**Strumenti Obsidian:** diagramma Mermaid `flowchart TD` per l'albero dei casi, tabella con una riga per caso (caso, conteggio, valore).

**Metodo canonico:** $\sum_k \binom{n}{k} \cdot (\text{scelte per le } k \text{ posizioni speciali}) \cdot (\text{scelte per le altre})$, oppure complementare.

**Esercizi nel vault:** `Conteggi di sequenze di caratteri` (es. 2).

---

## T3 — Soluzioni intere di un'equazione con vincoli (stelle e barre)

**Quando:** si distribuiscono oggetti **identici** in contenitori **distinti**, cioè si contano le soluzioni intere di $x_1 + \dots + x_k = n$ con vincoli sulle $x_i$.

**Passi tipici della soluzione**
1. Tradurre il testo in equazione e vincoli ($x_i \ge m_i$, $x_i \le M_i$).
2. Eliminare i vincoli inferiori con un cambio di variabile ($x_i' = x_i - m_i$).
3. Contare senza vincoli superiori con stelle e barre: $\binom{n + k - 1}{k - 1}$.
4. Gestire i vincoli superiori con il complementare (o inclusione–esclusione se sono più d'uno).
5. Controllo: verifica con un conteggio diretto per casi, se piccolo.

**Strumenti Obsidian:** sistema di vincoli in `aligned`, Mermaid per il passaggio "tutti − casi cattivi", tabella per il conteggio per casi.

**Metodo canonico:** stelle e barre + complementare / inclusione–esclusione.

**Esercizi nel vault:** `Conteggio delle biglie (identiche) nelle scatole`.
