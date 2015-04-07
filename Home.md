Ciao Peppe!
hehehe

cominciamo a committare il progetto:
- i file di configurazione di eclipse non devono essere caricati, vedi .gitignore
- la configurazione (nome sito, user e pass database, api keys) non deve essere nel codice ma definita in locale, per es. usando variabili d'ambiente
- il progetto deve essere pronto per il checkout e compilazione da riga di comando

i "bachi" di cui abbiamo parlato li inserisco qui perchè dovrebbero diventare test cases:
- utente non loggato: se clicca su "upvote" deve essere rediretto su login/registrazione
- nella pagina DisplayQuestion il menu non funziona