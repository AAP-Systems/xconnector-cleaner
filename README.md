# xConnector Cleaner

Tool web local care curăță datele zilnice de comenzi din **xConnector** și le pregătește pentru lipit direct în **Google Sheets**, păstrând structura exactă a coloanelor din spreadsheet-ul de ops.

Totul rulează 100% în browser — nimic nu se trimite pe un server.

## Ce face

1. Lipești copy-paste-ul brut din xConnector în panoul din stânga.
2. Tool-ul parsează automat comenzile, marchează duplicatele și afișează statistici (comenzi, plătite, pending COD, duplicate, total valoare).
3. Apeși **Copiază pentru Sheets** și lipești la primul rând gol din spreadsheet (coloana A).

## Formate de input suportate

Tool-ul detectează automat formatul liniei și aplică parsarea potrivită.

### Format A — tab-separated single-line (export admin)

Fiecare comandă este pe o singură linie, cu coloanele separate prin TAB. Tipic pentru selecția directă din tabelul admin / Shopify:

```
#12513	113.00 RON	Paid	Easy boxshopify_payments	15.00 RON	Fulfilled		31 Mar 2026 07:40		awb printat	
```

### Format B — multi-line din view-ul xConnector

Comanda se întinde pe mai multe rânduri (ID-ul și totalul pe primul rând, shipping/fulfillment/data pe rândurile următoare, până la `Shipping address` sau următorul `#`):

```
#12021 120.00 RON Pending Livrare standard Cash on Delivery (COD)
22.00 RON      Fulfilled
25 Mar 2026 05:30
Shipping address...
```

## Structura output-ului

Output-ul este tab-separated, exact pe pozițiile coloanelor A–K din spreadsheet-ul țintă:

| Col | Conținut          |
|-----|-------------------|
| A   | Order ID          |
| B   | Total price       |
| C   | Payment status    |
| D   | Courier           |
| E   | Shipping price    |
| F   | Fulfillment       |
| G   | *(gol)*           |
| H   | Data comandă      |
| I   | *(gol)*           |
| J   | AWB Printat       |
| K   | Duplicat          |

Coloanele **G** și **I** sunt lăsate intenționat goale ca să se alinieze peste formulele/coloanele calculate din Sheets fără să le suprascrie.

## Cum îl rulezi local

Dublu-click pe `index.html`. Se deschide în browser-ul default și e gata de folosit — nu are nevoie de server, build sau dependențe.

Alternativ, e disponibil și online prin GitHub Pages (vezi link-ul din descrierea repo-ului).

## Workflow zilnic

1. În xConnector / Shopify: selectează tabelul de comenzi cu `Ctrl+A`, copiază cu `Ctrl+C`.
2. Lipește în panoul din stânga cu `Ctrl+V`. Preview-ul și statisticile apar automat.
3. Click pe **Copiază pentru Sheets** → paste în spreadsheet pe primul rând gol.
