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

-- Controlla se hai gia una chiave

apri il terminale e verifica il contenuto della cartella nascota **.ssh**

**ls -al ~/.ssh**

Se vedi file chiamati id_25519 o id_rsa.pub,hai già una chiave .Se la cartella non esiste o è vuota, procedi al passo successivo.

-- Genera una nuova chiave SSH

Usa l'algoritomo ED25519(lo standard moderno piu sicuro e veloce rispetto al vecchio RSA)

**ssh-keygen -t ed25519 -C "tua.email@esempio.com"**

Il sistema ti farà tre domande:
 
 1. Dove Salvare la chiave : Premi Invio per accettar il percorso predefinito (~/.ssh/id_ed25519).
 
 2. Passphrase(passwod della chiave): Inserisci una password robusta(consigliato in amito Information Assurance) oppure primi INvio per lasciala vuota.

 3.Conferma passphrase : Ripeti la password e premi Invio.

 **Ora avrai due fie: id_ed25519(la tua chiave privata ,da non condividere mai) e id_ed25519.pub (la chiave publica).**

 -- Creare una nuova chiave con un nome diverso

 **ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_email -C "tua.email@esempio.com"**

 -- Cambiare l'etichetta della chiave()

 **ssh-keygen -c -f ~/.ssh/id_ed25519 -C "nuova.email@esempio.com"**

 ## Aggiungi la chiave all'SSH Agent

 Avvia l'agente in background e carica la tua chiave pricata affinchè il sistema la ricordi duranta la sessione.

 **eval "$(ssh-agent -s)"
     ssh-add ~/.ssh/id_ed25519.pub**

## Collega la chaive pubblica a GitHub

Visualizza il contenuto dela tua chaive pubblica nel terminale:

**cat ~/.ssh/id_ed25519.pub**

Copia l'intera riga che appare (inizia con **ssh-ed25519 AAAAC3... e finisce con la tua email).




