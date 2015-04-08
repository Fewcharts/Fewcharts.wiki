Ciao Peppe!
hehehe

cominciamo a committare il progetto:
- i file di configurazione di eclipse non devono essere caricati, vedi .gitignore

[come faccio? dovrei esportarlo in qualche modo, io prendo tutta la cartella del progetto e la copio dentro alla cartella di git... ora cerco di capire]

- la configurazione (nome sito, user e pass database, api keys) non deve essere nel codice ma definita in locale, per es. usando variabili d'ambiente

[queste info sono dentro alla classe DBConnectionUtil,come faccio ad escluderle?] 


- il progetto deve essere pronto per il checkout e compilazione da riga di comando

[io la compilazione la faccio da eclipse, non ho idea di come prepararlo da riga di comando]

i "bachi" di cui abbiamo parlato li inserisco qui perchè dovrebbero diventare test cases:
- utente non loggato: se clicca su "upvote" deve essere rediretto su login/registrazione
- nella pagina DisplayQuestion il menu non funziona
- [anche da loggato, i tastini di voto non funzionano, mi da un errore con il db, non riesce a comunicare...]