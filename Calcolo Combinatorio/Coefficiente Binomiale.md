Viene definito da due numeri: n e' il numero di elementi nell'insieme del tuo problema, esempi tipici sono il numero di carte in un mazzo, il numero di colori diversi, il numero di gusti diversi etc. etc., k e' invece il numero di elementi presenti nei sottoinsiemi che vuoi contare o piu' semplicemente il numero esatto di elementi combinabili di cui vuoi contare le possibili combinazioni.
E' un 
Che deriva da...
Serve per contare il numero di sottinsiemi di k elt distinti da un insieme di n elt e ha formula Bin(n,k). Si dice anche contare il numero di combinazioni di k elementi distinti da un insieme di n elementi da cui si deduce che in questo contesto combinazioni e sottoinsiemi sono termini interscambiabili.

Gode di proprieta' come: la proprieta' dipendenti da conti aritmetici tipo:    1. simmetrica Bin(n,k) = Bin(n,n-k)
2. Bin(n,0) = 1 = Bin(n,n) derivanti da considerazioni banali.
3. sum(k=1=> n-1), k = Bin(n,2)
4. sum(k=0 => n)Bin(n, k) = 2^k = cardinalita' insieme delle parti dell'insieme con n elementi cartesiano se stesso (?)

Metodo Bars and Stars: 
Costruisci "Una biiezione" tra gli oggetti da contare e una fila di puntini tutti nella stessa riga e caratterizzati dalla posizione, poi consideri dei separatori: ogni separatore separa due contenitori, quindi nel caso di k scatole o k raggruppamenti servono k-1 separatori