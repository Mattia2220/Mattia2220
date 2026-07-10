### Portfolio Progetti Mattia Falco

Data Analyst — analisi end-to-end su dataset reali, dalla pulizia del dato alla dashboard per il management, con un occhio sempre puntato al problema di business dietro ai numeri.

---

#### 📊 Progetti

**[Credit Risk Portfolio Analytics](https://github.com/Mattia2220/credit-risk-portfolio-analytics)**
Segmentazione del rischio su ~307.500 richieste di prestito (Home Credit Default Risk, Kaggle). Pipeline Bronze/Silver/Gold interamente in T-SQL, con uno scoring di rischio a regole (nessun ML) validato empiricamente sul tasso di default osservato: il rischio cresce in modo perfettamente monotono dal decile più sicuro al più rischioso (1,98% → 23,18%). Dashboard Power BI a 4 pagine per simulare soglie di approvazione e perdita attesa di portafoglio.

- 🛠️ **Skill**: T-SQL, architettura Medallion (Bronze/Silver/Gold), Window Functions (`NTILE`, `RANK`, `PERCENT_RANK`, running total), diagnosi/correzione bug di ingestion, Power BI (DAX, drill-through)
- 🎯 **Raccomandazione**: restringere l'approvazione ai decili di rischio più bassi riduce la perdita attesa cumulata più che proporzionalmente rispetto ai clienti esclusi — lo storico bureau (crediti in ritardo) è il segnale predittivo più forte, più di qualunque variabile anagrafica da sola.

**[E-commerce Customer Analytics](https://github.com/Mattia2220/ecommerce-customer-analytics)**
Analisi end-to-end su ~100.000 ordini e-commerce (Olist, Brasile 2016–2018): pipeline Python → SQL (Medallion) → Power BI. Segmentazione clienti con RFM, cohort analysis per la retention, e un'analisi che collega direttamente i ritardi di consegna alla soddisfazione cliente (recensioni: 4,3/5 se puntuali, 2,6/5 se in ritardo).

- 🛠️ **Skill**: Python (pandas, EDA, RFM segmentation, cohort analysis), SQL (architettura Medallion), Power BI (misure DAX, drill tra pagine)
- 🎯 **Raccomandazione**: la puntualità di consegna è il driver più forte della soddisfazione cliente, non la categoria di prodotto — investire in logistica ha probabilmente più impatto sulle recensioni che interventi sul catalogo. La base clienti è in gran parte "Hibernating"/"Lost": prioritaria una campagna di riattivazione mirata.

**[Manufacturing OEE Dashboard](https://github.com/Mattia2220/manufacturing-oee-dashboard)**
Monitoraggio OEE su 10.000 record macchina con architettura Medallion su SQL Server: root cause analysis dei guasti (torque e usura utensile come driver principali, non la temperatura), machine risk ranking con NTILE e identificazione di una soglia critica di usura utensile a 200 minuti oltre la quale il failure rate cresce in modo esponenziale.

- 🛠️ **Skill**: SQL (architettura Medallion, CTE, `ROW_NUMBER`, `NTILE`), data quality (null/duplicate check, outlier detection), Power BI (segnalibri, slicer, formattazione condizionale)
- 🎯 **Raccomandazione**: introdurre una policy di manutenzione preventiva per tutte le macchine oltre 200 minuti di usura utensile, dove il failure rate cresce esponenzialmente; i guasti termici (HDF, il più frequente) sembrano innescati da condizioni meccaniche a monte (torque, usura) più che da anomalie termiche dirette.

---

📫 falco.mattia00@gmail.com
