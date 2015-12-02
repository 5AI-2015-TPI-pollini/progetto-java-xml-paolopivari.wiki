# Descrizione del progetto
Questo software cerca in base alla località inserita il meteo attuale e altre informazioni. 

# Come funziona
Si utilizza la tecnologia XPath che ricava dal servizio di Geocoding di Google le informazioni di un indirizzo inserito dall’utente. Successivamente si collega ad un servizio online XML che ritorni il meteo attuale e mostri le informazioni con JavaFX. 
Quando si avvia il programma, esso chiederà un'autenticazione per il proxy, se fosse necessario, dopodiché si potrà inserire il nome della località di cui si vuole conoscere il meteo ed il programma restituirà la temperatura massima, minima, le condizioni del cielo, longitudine e latitudine. A questo punto si dovrà scegliere la voce per selezionare la località desiderata e a questo punto si potrà visualizzarne le informazioni.

