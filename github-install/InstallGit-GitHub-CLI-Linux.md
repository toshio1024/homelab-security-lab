
## Installa Git e GitHUub CLI su Linux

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
 
-- Impostare nome e email prima di poter impostare il tuo salvataggio

** git config --global use.name "username"
   git config --global use.email "tua-email@esempio.com"**

-- Colegarsia github browser dal terminale 

  **gh repo view --web**
 


