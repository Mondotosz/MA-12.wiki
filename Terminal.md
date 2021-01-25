## Personnaliser la shell
### Bash
* Creer un fichier .bashrc dans $HOME ou $HOME/.config/
    * Contenu : 
        ```bash
            export PS1="\[\033[36m\]\u\[\033[m\]@\[\033[32m\]\h:\[\033[33;1m\]\w\[\033[m\]\$ "
            export CLICOLOR=1
            export LSCOLORS=ExFxBxDxCxegedabagacad
            alias ls='ls -GFh'
    * Changer de shell
        ```bash
        chsh -s /bin/bash

## Personnaliser le terminal
### Terminal par defaut
* Ouvrir le terminal
    * Terminal>Preferences (command+,)
        * Use bright colours for bold text
        * Autre personnalisation a choix
## Commandes
* `pwd`
    pwd affiche le chemin de travail
* `diff`
    affiche la difference entre 2 fichiers
* `chown`
    permet de changer le proprietaire d'un dossier/fichier
* `chmod`
    permet de changer les permissions d'un fichier