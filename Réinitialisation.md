# Ligne de commande du terminal
## Formater la clé USB 
* Ouvrir disk Utility.app
* Sélectionner la clé USB --> Effacer
* Insérer le nom voulu pour la clé USB et Choisir le format
## Créer la clé bootable
### Big Sur
* Télécharger Big Sur sur [l'appstore](https://apps.apple.com/us/app/macos-big-sur/id1526878132?ls=1&mt=12)
```bash
sudo /Applications/Install\ macOS\ Big\ Sur.app/Contents/Resources/createinstallmedia --volume /Volumes/MyVolume
```
### Catalina
* Télécharger Catalina sur [l'appstore](https://apps.apple.com/us/app/macos-catalina/id1466841314?ls=1&mt=12)
```bash
sudo /Applications/Install\ macOS\ Catalina.app/Contents/Resources/createinstallmedia --volume /Volumes/MyVolume
```
## Installer l'OS
1. Brancher la clé USB
2. Presser la touche commande au démarrage de l'appareil
3. Boot sur la clé
