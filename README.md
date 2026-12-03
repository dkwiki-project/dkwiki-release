# dkwiki-release

Releases de l'app Android **DKWiki**, wiki francophone de Dragon Ball Z Dokkan Battle (wiki de fans non
officiel).

Ce dépôt ne contient que des **releases** : l'APK signé de chaque version, son empreinte SHA-256 et les notes
de version. Ni code, ni workflow, ni secret : les releases y sont publiées automatiquement depuis le dépôt de
l'app. Il est public pour que l'app puisse signaler une nouvelle version sans compte GitHub.

## Installer

1. Sur le téléphone Android (8.0 ou plus), ouvrir la [dernière release](../../releases/latest) et télécharger
   `dkwiki-X.Y.Z.apk`.
2. Ouvrir le fichier téléchargé et accepter l'installation ; Android demande la première fois d'autoriser le
   navigateur (ou le gestionnaire de fichiers) à installer des applications inconnues.
3. Pour une mise à jour (signalée par l'app au démarrage) : même procédure, la nouvelle version s'installe
   par-dessus l'ancienne, sans perdre ses réglages.

## Vérifier un APK (facultatif)

```bash
sha256sum -c dkwiki-X.Y.Z.apk.sha256                       # fichier intact
apksigner verify --print-certs dkwiki-X.Y.Z.apk            # signature (SDK Android, build-tools)
```

Toutes les versions sont signées avec la même clé : Android refuse une mise à jour signée autrement.

## Ce que fait l'app

Elle affiche le site DKWiki dans une fenêtre dédiée, avec retour arrière, recherche dans la page et page hors
connexion. Contenu et interface viennent du site : ils se mettent à jour sans réinstaller l'app. Les liens vers
d'autres sites s'ouvrent dans le navigateur du téléphone. L'app ne demande que l'accès à Internet et à l'état du
réseau, ne collecte rien et ne contient pas de publicité.

Dragon Ball Z Dokkan Battle et ses contenus appartiennent à leurs ayants droit.
