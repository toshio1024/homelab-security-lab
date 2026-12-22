# Secure Shell(SSH)

Il Protocollo SSH è un protocollo di rete (livello applicativo, di solito su porta TCP 22) che permette di collegarsi a un computer o server remoto e scambiare dati in modo cifrato.È nato per sostituire strumenti vecchi e insicuri come Telnet ,che trasmettevano comandi e passowrd in chiaro.

## A cosa serve
- Gestione remota : aprire una shell per eseguire comandi ,configurare server o controllare file.
-- Trasferimento file: spostare archivi in sicurezza (es.tramite strumenti basati su ssh come SFTP/SCP).
-- Port forwarding/ tunneling : instradare il traffico di specifiche porte attraverso il cnale cifrato (utile,per esempio, per raggiungere un servizio interno) 

## SSH durante la configurazione github

Il computer utilizzera uan coppia di chiavi crittografice(una pubblica e una privata) per autenticarsi con github, eliminia la nece4ssita di inserire password o token ogni volta checarichi o Scarici codice.

**Per chi si occupa di Information Assurance Cybersercurity,SSH è la scelta consigliata perche è lo s standard industriale per le connessioni sicure**

-- Generazione/Rilevamento delle chiavi
  
gh auth login controllerà se hai gia una chiave SSH sul tuo Linux(~/.ssh/).Se non c'è, te ne creera una nuova (solitammente di tipo ed25519,molto sicura) e ti chiederà se vuoi proteggerla con uan apssword aggiuntiva(passphrase).

-- Caricamento automatico : A differenza del metodo manuale (dove dovresti copiare e incollare la chaive sul sito di GitHub). gh caricherà automaticamente la tua chiave pubblica nel tuo profilo GitHub dopo la verifica nel browser.

-- Formato diverso dei repository : Quando clonerai un progetto,l'indirizzo non inizierà più con **https://github.com...** ma avra questo formato : **git@hub.com:tuo-nome/homelab-hardenin.git**.

## Generare una chiave e configurare manualmente una chiave SSH


