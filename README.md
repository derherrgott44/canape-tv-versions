<p align="center">
  <img src="banniere.png" alt="Canapé TV" width="640">
</p>

# Canapé TV — versions publiées

Ce dépôt ne contient pas de code : seulement les versions publiées de Canapé TV, une application
Android TV (Fire TV, NVIDIA Shield et autres boîtiers Android TV, Android 9 minimum). Chaque
Release porte l'APK signé (`canape-tv-<version>.apk`), son empreinte SHA-256 (`.sha256`) et une
copie au nom fixe (`canape-tv.apk`).

L'application ne contient aucun serveur ni identifiant : chacun saisit les siens au premier
lancement.

## Première installation

Lien qui désigne toujours la dernière version :

https://github.com/derherrgott44/canape-tv-versions/releases/latest/download/canape-tv.apk

**Fire TV**

1. Installer l'application **Downloader** depuis l'Appstore Amazon.
2. Paramètres › Ma Fire TV › Options pour les développeurs › Installer des applications
   inconnues : autoriser **Downloader**.
3. Dans Downloader, saisir le lien ci-dessus, puis installer.

**NVIDIA Shield et autres boîtiers Android TV**

1. Installer l'application **Downloader** depuis Google Play.
2. Paramètres › Préférences de l'appareil › Sécurité et restrictions › Sources inconnues :
   autoriser **Downloader**.
3. Dans Downloader, saisir le lien ci-dessus, puis installer.

Par ADB : `adb install -r canape-tv.apk`.

## Mises à jour

L'application vérifie elle-même la dernière Release et propose la mise à jour. Pour qu'elle
puisse l'installer, autoriser aussi **Canapé TV** à installer des applications inconnues (même
réglage que pour Downloader).

Les Releases sont publiées avec un script de publication ; ne pas en créer à la main.
