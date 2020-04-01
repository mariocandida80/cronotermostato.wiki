In questa guida non vi spiegherò cos'è o come funziona HACS ma solo come installarlo.

Per prima cosa scaricare l'ultima versione di HACS <a href="https://github.com/custom-components/hacs/releases/latest">qui</a> e cliccare su hack.zip.
Decomprimere il file e copiare tutto il contenuto nella cartella custom_components.
Vi dovrete ritrovare una cartella hacs dentro la cartella custom_components.
Riavviare Home Assistant.
Ora bisogna creare un token su GitHub per accedere ad HACS.
Andare alla <a href="https://github.com/settings/tokens">pagina di creazione token.</a> Accedere con il proprio account, se non si ha un account, crearlo.
Cliccare su "Generate new token" in alto a destra; si aprirà una pagina, in note scrivete HACS e lasciare tutti i campi come sono e andare in basso e cliccare su "Generate token". Copiate il token appena generato; sarà una serie ti numeri e lettere.
Aprire Home Assistant e andare in impostazioni e poi in integrazioni.
Cliccare su + e poi nella casella di ricerca scrivere hacs.
Sotto "GitHub Personal Access Token" inserire il token copiato in precedenza.
Cliccare su fine.
Sulla barra a sinistra vi apparirà "comunity"; al primo avvio potrebbe metterci un po' per caricare tutto, è normale.