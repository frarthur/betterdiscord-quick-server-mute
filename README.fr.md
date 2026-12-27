<p align="right"><a href="README.md"><kbd>&nbsp;🇬🇧&nbsp;English</kbd></a></p>

# QuickServerMute

Plugin [BetterDiscord](https://betterdiscord.app/) qui ajoute un bouton de mute en un clic sur chaque serveur et chaque dossier de la barre des serveurs Discord. L'état est visible d'un coup d'œil grâce à une cloche colorée.

![Démo de QuickServerMute](images/Discord_gif_mute-unmute.gif)

## Fonctionnalités

- Mute/démute un serveur en un clic
- Mute ou démute tout un dossier d'un coup
- Cloche rouge si muet, orange si le dossier n'est que partiellement muet
- Icônes des serveurs muets grisées
- Bouton visible au survol pour les éléments non muets
- Notification de confirmation et support du clavier

## Prérequis

- Discord Desktop (ne fonctionne pas dans la version navigateur)
- [BetterDiscord](https://betterdiscord.app/) installé

## Installation

1. Copie `QuickServerMute.plugin.js` dans le dossier des plugins BetterDiscord :
   - Windows : `%AppData%\BetterDiscord\plugins`
   - macOS : `~/Library/Application Support/BetterDiscord/plugins`
   - Linux : `~/.config/BetterDiscord/plugins`
2. Dans Discord, ouvre **Paramètres → BetterDiscord → Plugins** et active **QuickServerMute**.

## Utilisation

- Survole une icône de serveur et clique sur la cloche pour muter le serveur ; clique à nouveau pour le démuter.
- Survole un dossier et clique sur sa cloche pour muter tous ses serveurs ; clique à nouveau pour les démuter.

La cloche d'un dossier est rouge quand tous ses serveurs sont muets et orange quand une partie seulement l'est.

Le plugin s'appuie sur des modules internes non documentés de Discord : une mise à jour de Discord peut le casser en attendant un correctif. En cas de souci, ouvre la console développeur (`Ctrl+Maj+I`) et cherche les messages `[QuickServerMute]`.
