## Personnaliser la shell

### Bash

- Créer un fichier .bashrc dans $HOME ou $HOME/.config/
  - Contenu :
    ```bash
        export PS1="\[\033[36m\]\u\[\033[m\]@\[\033[32m\]\h:\[\033[33;1m\]\w\[\033[m\]\$ "
        export CLICOLOR=1
        export LSCOLORS=ExFxBxDxCxegedabagacad
        alias ls='ls -GFh'
    ```
  - Changer de shell
    ```bash
    chsh -s /bin/bash
    ```

## Personnaliser le terminal

### Terminal par défaut

- Ouvrir le terminal
  - Terminal>Preferences (command+,)
    - Use bright colours for bold text
    - Autre personnalisation a choix

## Commandes

```bash
# Afficher le manuel d'une commande
> man $command

# Afficher le chemin de travail
> pwd

# Lister les fichiers et dossiers
> ls

# Changer de dossiers de travail
> cd $pathToNewFolder

# Changer le propriétaire d'un fichier/dossier
> chown $owner:$group $file

# Changer les permissions d'un fichier
> chmod $permissions $file

# Afficher la différence entre deux fichiers
> diff $file1 $file2

# Envoyer l'output d'une commande A vers une commande B
> $A | $B

# Filtrer une output
> grep $filtre $input
```

## Utilitaires
Il existe plusieurs programmes en ligne de commande utilisés régulièrement.
Voici les principaux.
- Éditeurs de texte
  - nano : simple d'utilisation
  - vim : complexe orienté poweruser
- Moniteurs de ressources
  - top : basic, liste les processus et status des différentes ressources système
  - htop : plus userfriendly, ajoute des fonctionnalités, une représentation visuelle des ressources et utilise des couleurs
- Utilitaires de disques
  - parted : permet de partitionner des disques
  - fdisk : même fonction que parted sauf que les modification sont appliquées après confirmation