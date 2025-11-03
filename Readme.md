# Configurazione base di un PC con Ubuntu 24.04
* installa le applicazioni che uso di frequente
* non importa i dati del browser Chromium (bookmarks, password, extension...)

## Come funziona:
* se `ansible` non è installato si può installare con `install_ansible.sh`
* lanciare il playbook con `ansible-playbook -i hosts.yaml provision.yaml --ask-become`
  * nota: prende l'utente dalla env var USER



