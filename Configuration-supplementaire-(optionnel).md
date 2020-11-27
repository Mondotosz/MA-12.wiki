# Configuration optionnel
## [Home brew](https://brew.sh/)
Homebrew est un package manager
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
## [powerlevel10k](https://github.com/romkatv/powerlevel10k#homebrew)
Powerlevel10k est un theme pour la shell zsh
### Avec Homebrew
```bash
brew install romkatv/powerlevel10k/powerlevel10k
echo 'source /usr/local/opt/powerlevel10k/powerlevel10k.zsh-theme' >>~/.zshrc
```
### Manuellement
```bash
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ~/powerlevel10k
echo 'source ~/powerlevel10k/powerlevel10k.zsh-theme' >>~/.zshrc
```
## [Karabiner](https://karabiner-elements.pqrs.org/)
Karabiner est un outils open source permettant de facilement modifier les raccourcis clavier
### Installation
* Telecharger et executer le logiciel sur le site officiel
### Configuration
* Raccourcis windows disponible sur [rux616/karabiner-windows-mode](https://github.com/rux616/karabiner-windows-mode)
