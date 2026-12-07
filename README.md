# SAVOIR-IA

Projet Android natif Kotlin pour un assistant pédagogique francophone.

## État de cette livraison
Cette archive fournit une base Android autonome avec interface, canevas pédagogiques et exports de documents compatibles.
**Le moteur Qwen local n'est pas encore intégré.** L'activation hors connexion nécessite un runtime Android natif compatible et les fichiers du modèle adaptés. Cette étape doit être validée avant de présenter l'application comme une IA hors connexion.

## Compilation
Le workflow GitHub Actions `.github/workflows/build-android.yml` installe Gradle 8.9, compile `app` et publie l'APK comme artefact.

## Installation
Après une compilation réussie : GitHub > Actions > exécution verte > Artifacts > SAVOIR-IA-APK.
