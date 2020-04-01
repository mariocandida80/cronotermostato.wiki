In questa guida non vi spiegherò cosa sono i packages ma solo come installarli.

Vediamo come fare:
1) creare la cartella packages allo stesso livello del file configurazione.yaml (mi raccomando con la s finale).
2) aprire il file configurazione.yaml, andare al secondo rigo, sotto ad homeassistant:, ed aggiungere la    seguente stringa: packages: !include_dir_named packages (preceduto da 2 spazi)
3) riavviare Home Assistant.

Bisogna avere almeno un'automazione Home Assistan, una qualsiasi altrimenti vi darà errore.

Per installare un package vi basterà ricopiare il file yaml nella cartella packages.
Se il package contiene solo automazioni o script, potrete riavviare solo quelle mentre se contiene entità dovrete riavviare Home Assistant.
