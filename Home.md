Ciao Peppe!
hehehe

cominciamo a committare il progetto:
- i file di configurazione di eclipse non devono essere caricati, vedi .gitignore

q: come faccio? dovrei esportarlo in qualche modo, io prendo tutta la cartella del progetto e la copio dentro alla cartella di git... ora cerco di capire

a: su heroku devi deployare i sorgenti non il .war Segui il tutorial sulla pagina https://devcenter.heroku.com/articles/getting-started-with-java#introduction
Se non riesci comincia a deployare l'app di esempio del tutorial e prendi confidenza con tutta la toolchain e con il processo, alla fine ripeti i passi col sorgente di fewcharts 

- la configurazione (nome sito, user e pass database, api keys) non deve essere nel codice ma definita in locale, per es. usando variabili d'ambiente

q: queste info sono dentro alla classe DBConnectionUtil,come faccio ad escluderle? 
a: devi scrivere del codice che ti permette di caricare le info da un file di testo che sarà opportunamente escluso dal repository. Potresti guardare questi esempi (salta il punto 1) http://www.mkyong.com/java/java-properties-file-examples/

- il progetto deve essere pronto per il checkout e compilazione da riga di comando

q: io la compilazione la faccio da eclipse, non ho idea di come prepararlo da riga di comando]

a: se segui il tutorial si occupa heroku di compilare il progetto, a quel punto dovrebbe essere possibile sincronizzare questo repository con quello che usa heroku internamente e fare il checkout per avere un progetto funzionante indipendente da eclipse 

i "bachi" di cui abbiamo parlato li inserisco qui perchè dovrebbero diventare test cases:
- utente non loggato: se clicca su "upvote" deve essere rediretto su login/registrazione
- nella pagina DisplayQuestion il menu non funziona

q: anche da loggato, i tastini di voto non funzionano, mi da un errore con il db, non riesce a comunicare...

a: se il db funziona parzialmente potrebbe esserci un problema di permessi, un modo per scoprirlo è guardare i file di log, anche questo è spiegato nel tutorial di heroku

**Consiglio:** comincia col tutorial su heroku, seguilo alla lettera deployando il progetto di esempio, per il momento non preoccuparti del tuo codice. Poi comincia a farti il file di properties sul progetto locale e configuralo per usare il db locale, poi porta le modifiche su heroku seguendo gli stessi passi del tutorial, e configuralo per usare il db su heroku, a questo punto ti troverai con due applicazioni, quella locale e quella su heroku, completamente indipendenti, anche nei dati. In questo modo tieni l'app su heroku in produzione e quella in locale per lo sviluppo. L'app in locale la tieni sincronizzata su questo repository e quando vuoi fare un rilascio non devi far altro che entrare nel repository di heroku con heroku toolbet e fai un checkout di questo repository e hai finito.

   