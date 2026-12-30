
## Installa Git e GitHub CLI su Linux

- Apri il terminale e installa i pacchetti necessari(Ubuntu/Debian)
   
   sudo apt update 
   sudo apt install git gh -y

- Collega il terminale al tuo account
  
  **gh auth login**
  
 Sceglie SSH , cosa succede nel concreto

  Generazione/Rilevamento delle chiavi: gh auth login controllerà se hai già una 
                                        chiave SSH sul tuo dispositivo Linux.

 [Generare una chiave e configurare manualmente una chiave SSH](./ssh.md#genera-una-chiave-e-configurare-manualmente-una-chiave-ssh)

--Controllare che il collegamento sia avvenuto con successo

   **ssh -T git@github.com**
 
-- Configurare l'identità locale

**git config --global use.name "username"**
   **git config --global use.email "tua-email@esempio.com"**

-- Collegarsi a github browser dal terminale 

  **gh repo view --web**

-- Caricare tutto su github

  **git status**
    **git add .**
    **git commit -m "Aggiunta cartella progetti e primo laboratorio"**
    **git push**

-- Aggiungere solo una cartella specifica
  
  1. Aggiungere una sola cartella.
     
     **git add progetti/**

  2. Aggiungere un singolo file specifico.

       **git add progetti/01-firewall.md**

  3. Aggiungere piu file o cartelle specifici insieme.

     **git add README.md progretti/01-firewall.md

    
 


