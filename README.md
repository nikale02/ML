# ML Academy — RWTH Machine Learning WS 2026/27

Piattaforma statica per lo studio del corso di Machine Learning (Prof. Bastian Leibe), costruita sui PDF caricati in questa conversazione.

## Contenuto
- Dashboard con progressi locali e countdown al primo appello indicato nel materiale organizzativo.
- 12 lezioni: concetti, spiegazioni, formule, esempi svolti, errori tipici e domande di autoverifica.
- 5 laboratori interattivi: linear regression, sigmoid/logistic, Bayes posterior, soft-margin SVM e singolo neurone.
- Quiz con 24 domande e spiegazioni.
- 20 flashcards filtrabili per argomento.
- Le 3 exercise sheets e le relative solution slides originali.
- Tutti i PDF principali delle 12 lezioni e il documento organizzativo.

## Avvio locale
Apri `index.html` in un browser. Tutti i contenuti del sito sono incorporati nella pagina; i PDF sono in `materials/`.
In alternativa esegui `python -m http.server 8000` nella cartella del progetto e apri `http://localhost:8000`.

## Pubblicazione su GitHub Pages
1. Crea un repository GitHub, ad esempio `ml-academy`.
2. Carica `index.html`, `README.md` e la cartella `materials/` nella root del repository.
3. Apri Settings → Pages.
4. In Build and deployment scegli Deploy from a branch.
5. Seleziona branch `main`, cartella `/ (root)`, quindi Save.
6. Dopo la pubblicazione, il sito sarà disponibile all'indirizzo mostrato da GitHub Pages.

## Progressi
Le lezioni completate vengono salvate in `localStorage` del browser. Non c'è login, backend o sincronizzazione tra dispositivi.

## Accuratezza e limiti
Le spiegazioni sono una rielaborazione didattica costruita sulla struttura e sugli argomenti dei PDF. I PDF originali inclusi sono la fonte primaria per notazione, dettagli, figure e dimostrazioni del docente. Gli esempi numerici sono esplicitamente illustrativi quando non provengono dagli esercizi ufficiali.
CNN, RNN e Attention/Transformers sono citati nell'outline delle slide, ma nel materiale fornito non sono presenti lezioni dedicate a questi argomenti: non vengono presentati come contenuti approfonditi del pacchetto.
