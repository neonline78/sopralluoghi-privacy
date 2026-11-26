# Informativa sulla Privacy – Sopralluoghi Peritali

*Ultimo aggiornamento: 26 novembre 2026*

Sopralluoghi Peritali consente di creare e gestire pratiche di sopralluogo, acquisire contenuti multimediali e trasferire i file alle destinazioni selezionate dall’utente. Questa informativa descrive quali dati vengono trattati, per quali finalità e come gestirli.

## 1. Dati e funzioni del dispositivo

- **Posizione precisa e approssimativa:** le coordinate vengono usate per geolocalizzare il sopralluogo, ricavarne l’indirizzo, applicare il sigillo peritale e verificare la distanza quando si importano foto o video dal rullino. Alcuni dati di luogo possono comparire nei file o nei PDF del sopralluogo.
- **Foto, video e relativi metadati:** vengono acquisiti con la fotocamera o importati su scelta dell’utente. L’app può applicare il sigillo alle immagini importate e creare miniature o fotogrammi per il PDF, se configurato.
- **Audio e dettatura:** il microfono è usato per registrare video e note vocali. La dettatura può coinvolgere il servizio di riconoscimento vocale configurato sul dispositivo, secondo le impostazioni e le condizioni del relativo fornitore.
- **Documenti:** lo scanner consente di acquisire documenti cartacei da allegare alla pratica.
- **Dati e file della pratica:** comprendono informazioni inserite dall’utente, note, documenti, foto, video, audio e PDF. Sono conservati nella cartella privata dell’app sul dispositivo fino a quando l’utente li elimina, usa le funzioni di pulizia o disinstalla l’app.

L’app non richiede la creazione di un account Sopralluoghi e non usa i contenuti delle pratiche per pubblicità o profilazione.

## 2. Trasferimento e servizi di terze parti

La sincronizzazione è avviata dall’utente o secondo le impostazioni da lui scelte. I file vengono trasferiti alla destinazione configurata:

- **Google Drive:** l’app usa l’accesso limitato ai file creati o gestiti dall’app (drive.file) nell’account Google collegato. Non accede agli altri file del Drive.
- **Dropbox:** se selezionato, l’app autorizza l’accesso alla cartella dell’app Dropbox e trasferisce i file scelti dall’utente. L’autorizzazione è limitata alle funzioni necessarie per caricare contenuti e leggere i metadati.
- **NAS tramite SMB:** se configurato, i file vengono inviati direttamente al server indicato dall’utente, sulla rete raggiungibile dal dispositivo. L’app non gestisce il NAS. La cifratura del trasferimento dipende dal protocollo e dalle impostazioni del NAS; l’app non garantisce che ogni configurazione SMB cifri il traffico.
- **Google Play Billing:** Google gestisce gli acquisti e gli abbonamenti. L’app non riceve né conserva i dati della carta di pagamento.
- **Servizi Google e Android:** la geocodifica, la scansione documenti e il riconoscimento vocale possono coinvolgere i servizi configurati sul dispositivo o forniti da Google, secondo le relative condizioni.

Gli archivi cloud e i servizi citati trattano i dati secondo le proprie condizioni e informative. L’utente sceglie se collegarli e quali pratiche trasferire. Le copie remote restano sotto il controllo dell’utente e del fornitore di destinazione; eliminarle dal telefono non le elimina automaticamente dal cloud o dal NAS.

## 3. Suggerimenti, richieste e cancellazione

Il modulo **Suggerimenti e richieste** è facoltativo. Quando l’utente lo invia, l’app trasmette tramite HTTPS l’indirizzo email inserito, il testo del messaggio e la versione dell’app a un servizio Google Apps Script configurato dallo sviluppatore. Il servizio inoltra la segnalazione alla casella email di supporto. Il modulo non allega automaticamente foto, video, documenti o dati delle pratiche.

Email e messaggio vengono conservati nella casella di posta del destinatario secondo le normali regole del servizio email. Per chiedere la cancellazione di una segnalazione già inviata, l’utente può inviare un’altra segnalazione dal modulo indicando lo stesso indirizzo email e chiedendo esplicitamente la cancellazione del messaggio precedente, oppure usare il recapito di supporto indicato nella scheda Google Play. Lo sviluppatore rimuoverà il messaggio identificabile dalla casella di supporto; eventuali copie residue o backup gestiti dal provider email seguono le regole di conservazione di tale provider e non sono sotto il controllo dell’app.

I file locali delle pratiche possono essere eliminati dall’utente tramite l’app o disinstallando l’app. Per eliminare copie già trasferite, l’utente deve intervenire direttamente nell’account Drive, Dropbox o nel NAS di destinazione: l’app e lo sviluppatore non possono rimuoverle da tali archivi per conto dell’utente. L’app non gestisce account personali Sopralluoghi né dati di pratica su server dello sviluppatore.

## 4. Sicurezza

Le comunicazioni con Google Drive, Dropbox e il servizio del modulo di segnalazione usano connessioni HTTPS. Le credenziali del NAS e i token Dropbox conservati dall’app sono cifrati sul dispositivo con AES-GCM e una chiave custodita in Android Keystore. La cifratura del traffico SMB verso un NAS dipende invece dalle impostazioni del server e della rete scelta dall’utente. È consigliabile configurare il NAS per usare SMB cifrato e proteggere il dispositivo con un metodo di blocco.

## 5. Contatti

Per domande su questa informativa, richieste di cancellazione delle segnalazioni o altre richieste relative ai dati, usare il modulo Suggerimenti e richieste oppure l’indirizzo di supporto indicato nella scheda dell’app su Google Play.
