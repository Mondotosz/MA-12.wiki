# Configuration optionnel
## [Home brew](https://brew.sh/) (Package manager)
### En utilisant le script d'installation (Recommandé)
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
### Manuellement
```bash
# Definir l'emplacement de l'installation
cd $HOME
# Cloner homebrew (necessite git)
git clone https://github.com/mxcl/homebrew.git
# Exporter notre installation dans le PATH (Remplacer $HOME avec votre chemin d'installation precedent)
export PATH=$HOME/homebrew/bin:$PATH
```