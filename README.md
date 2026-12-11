<p align="center">
  <img src="banniere.png" alt="Canapé TV" width="640">
</p>

# Canapé TV — versions publiées

Ce dépôt ne contient pas de code : seulement les versions publiées de Canapé TV, une application
Android TV et téléphone Android (Fire TV, NVIDIA Shield et autres boîtiers Android TV, téléphones
Android ; Android 9 minimum). Chaque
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

**Téléphone Android**

1. Sur le téléphone, ouvrir le lien ci-dessus dans le navigateur : l'APK se télécharge.
2. Ouvrir le fichier téléchargé ; Android demande d'autoriser le navigateur (ou l'app Fichiers) à
   installer des applications inconnues : accepter, puis installer.

L'application se présente en portrait pour parcourir le catalogue et passe en paysage pour
regarder. Hors Wi-Fi, elle prévient avant chaque lecture (un film consomme environ 1 à 3 Go par
heure).

Par ADB : `adb install -r canape-tv.apk`.

## Mises à jour

L'application vérifie elle-même la dernière Release et propose la mise à jour. Pour qu'elle
puisse l'installer, autoriser aussi **Canapé TV** à installer des applications inconnues (même
réglage que pour Downloader).

Les Releases sont publiées avec un script de publication ; ne pas en créer à la main.
