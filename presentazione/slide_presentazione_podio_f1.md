# Prevedere il podio di Formula 1

**Un confronto tra modelli di machine learning su dieci stagioni di Formula 1**  
[Nomi del gruppo] · SUPSI · Machine Learning

## 1 · Che cosa vogliamo prevedere?

- Prima di ogni GP, stimiamo per ciascun pilota la probabilità di arrivare tra i primi tre.
- Selezioniamo i tre piloti con la probabilità più alta.
- La metrica principale è il **numero medio di piloti a podio indovinati per GP**, da 0 a 3. Conta il nome del pilota, indipendentemente dal piazzamento.

## 2 · Come abbiamo preparato il dataset

- Abbiamo raccolto da **Jolpica F1 tramite FastF1** i risultati delle gare principali dal **2017 al 2026**.
- Il dataset contiene **4.364 risultati pilota distribuiti su 216 GP**. Ogni riga rappresenta un pilota in una gara.
- Abbiamo verificato i round, i duplicati pilota–GP e la presenza di tre piazzamenti a podio per gara.
- Il target `is_podium` vale **1** per i primi tre e **0** per gli altri. Qualifiche e Sprint sono escluse dall’esperimento.

## 3 · Le feature prima della partenza

| Segnale | Feature | Che cosa descrive |
|---|---|---|
| **Pilota** | Posizione media nelle ultime cinque gare | La forma recente del pilota |
| **Scuderia** | Punti medi della scuderia negli ultimi cinque GP | La competitività recente del team |
| **Circuito** | Posizione media del pilota nelle visite precedenti alla stessa pista | I risultati storici su quel tracciato |

Le altre quattro feature sono **posizione nell’ultimo GP, frequenza recente di podio, punti medi stagionali e frequenza recente di ritiri**. Tutte usano risultati precedenti al GP da prevedere. Grazie all’identificativo del circuito, São Paulo GP e Brazilian GP confluiscono entrambi nello storico di Interlagos.

## 4 · Come abbiamo evitato di usare il futuro

| Periodo | Utilizzo |
|---|---|
| **2017–2023** | Addestramento e ricerca degli iperparametri con `GridSearchCV` e fold temporali |
| **2024–2025** | Confronto e scelta del modello |
| **2026** | Test finale su 23 GP, dopo il riaddestramento sul 2017–2025 |

Tutti i piloti dello stesso GP rimangono nello stesso insieme. La pipeline apprende le mediane per l’imputazione e i parametri di standardizzazione, dove applicabile, **solo dai dati di addestramento**. Per prevedere Abu Dhabi si possono usare i risultati del Qatar, perché sono già disponibili a quel punto.

## 5 · Quale modello abbiamo scelto?

**Validation 2024–2025 · 48 GP**

| Modello | Posti a podio indovinati | Media per GP |
|---|---:|---:|
| **Regressione logistica** | **82/144** | **1,71/3** |
| Soft voting | 80/144 | 1,67/3 |
| KNN | 77/144 | 1,60/3 |
| Random Forest | 76/144 | 1,58/3 |

Abbiamo scelto la **regressione logistica con `C = 1`** perché ha ottenuto il punteggio più alto sulla metrica principale. Il soft voting combina le probabilità dei tre classificatori e nel confronto arriva a due nomi corretti di distanza.

## 6 · Risultati sul test 2026

- **Regressione logistica:** 37 posti indovinati su 69, pari a **1,61 su 3 per GP**.
- **Regola semplice:** 27 su 69, pari a **1,17 su 3 per GP**. Seleziona i tre piloti con il piazzamento medio migliore nelle ultime cinque gare.
- Il modello ha trovato **10 nomi corretti in più** sulle stesse 23 gare.
- Con la decisione binaria standard il recall della classe podio è **0,29**. Nella previsione finale ordiniamo i piloti per probabilità e ne scegliamo sempre tre.

*Visual da inserire: il grafico del notebook con il numero di GP in cui ciascun metodo ha indovinato 0, 1, 2 o 3 piloti.*

## 7 · Una previsione concreta · Abu Dhabi 2026

| Tre favoriti del modello | Probabilità stimata | Podio reale |
|---|---:|---|
| Andrea Kimi Antonelli | 61,0% | Sì, 3° |
| Max Verstappen | 48,6% | Sì, 1° |
| George Russell | 39,4% | No |

**Risultato: 2 piloti indovinati su 3.** Il modello ha selezionato Antonelli e Verstappen, mentre il terzo nome del podio reale era Oscar Piastri. La previsione retrospettiva usa le informazioni disponibili prima del GP. Il risultato della gara serve a verificare i tre nomi.

## 8 · Come potremmo arrivare a 2,2–2,5 su 3?

- **Prima del weekend:** dare alla forma della scuderia un valore iniziale basato sul finale della stagione precedente e ridurne il peso man mano che arrivano i nuovi risultati. Valutare l’effetto soprattutto nei primi GP.
- **Prima della gara:** provare una versione con **posizione in griglia** e **passo gara nelle prove libere**, misurando quanto migliorano le previsioni quando quei dati sono disponibili.
- **Misurare il guadagno:** aggiungere un gruppo di informazioni alla volta, confrontare i risultati sugli stessi GP con validazione temporale e confermare il miglioramento su gare tenute da parte.

**2,2–2,5 su 3 è un obiettivo da verificare.** Su 23 GP vorrebbe dire indovinare all’incirca **51–58 posti a podio**, rispetto ai 37 attuali. La griglia è il primo esperimento proposto per la versione pre-gara perché aggiunge un’informazione specifica sul weekend.

## Ringraziamenti

**Grazie per l’attenzione.**  
Domande?
