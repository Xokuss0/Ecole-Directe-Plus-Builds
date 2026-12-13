# Ecole Directe Plus — builds Android

APK de l'application Android Ecole Directe Plus. Ce dépôt existe parce que le dépôt du site
(`Magic-Fish-Labs/Ecole-Directe-Plus`) ne joint aucun fichier APK à ses versions : les builds
Android sont donc publiés ici, avec le même numéro de version que le site.

## Installer

Télécharge `EcoleDirectePlus-<version>.apk` dans la dernière version, puis ouvre le fichier
sur le téléphone. Autorise « Installer des applications inconnues » pour le navigateur ou le
gestionnaire de fichiers si Android le demande.

L'APK est signé avec une clé de test Android Debug : il s'installe hors Play Store et se met
à jour seulement si la clé de signature reste la même.

## Mises à jour

L'application vérifie elle-même ce dépôt (Réglages → Paramètres avancés → Version de
l'application) et installe l'APK joint à la dernière version. Une version sans APK est
ignorée. Les téléphones encore en 0.5.0 doivent installer la 0.5.1 à la main une fois.

## Vérifier le fichier

Chaque version indique la taille et le SHA-256 de l'APK. Après téléchargement :

```shell
sha256sum EcoleDirectePlus-<version>.apk
```
