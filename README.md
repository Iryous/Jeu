# Défense des Âges

Jeu de tower defense en français, jouable dans un navigateur ou dans l’application Android.

## Télécharger l’APK

À chaque mise à jour de `main`, GitHub Actions construit l’application Android. Ouvre l’exécution **Build Android APK** dans l’onglet **Actions**, puis télécharge l’artefact `defense-des-ages-debug-apk`.

Pour lancer la construction manuellement, utilise **Actions → Build Android APK → Run workflow**.

## Construction locale

Installe JDK 17, Gradle 8.9 et Android SDK Platform 35, puis exécute :

```sh
cd android
gradle assembleDebug
```

L’APK de débogage est généré dans `android/app/build/outputs/apk/debug/app-debug.apk`.
