# HandScale Diet Tracker

[English](README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Español](README.es.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Português](README.pt-BR.md) | [Türkçe](README.tr.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md) | [Русский](README.ru.md)

Une application de suivi alimentaire dans le navigateur : importez une photo de votre repas avec votre main ; Gemini estime la portion et les valeurs nutritionnelles à partir de vos mesures.

## Fonctionnalités

- Calcule les objectifs quotidiens de calories et de macronutriments
- Utilise la longueur de la main et la largeur de la paume comme échelle
- Analyse les photos de repas avec Gemini Vision
- Enregistre repas, totaux quotidiens et calendrier
- Utilise le stockage du navigateur si Firebase n'est pas configuré

## Exécution locale

Dans le dossier du projet :

```bash
python3 -m http.server 8080
```

Ouvrez `http://localhost:8080`. L'ouverture directe de `index.html` est possible, mais un serveur local est recommandé.

## Configurer l'API Gemini gratuite

1. Créez une clé Gemini API dans [Google AI Studio](https://aistudio.google.com/app/apikey).
2. Dans l'application, ouvrez **API & Local Setup** et enregistrez la clé.
3. Dans **Profile Setup**, saisissez votre profil, la longueur de votre main et la largeur de votre paume en cm.
4. Importez une photo contenant le repas et votre main, puis lancez l'analyse.

La clé n'est enregistrée que dans le localStorage de ce navigateur. Ne l'ajoutez jamais à `index.html`, à Git ou à un ordinateur partagé.

## Publier avec GitHub Pages

Envoyez `index.html` et les README sur la branche par défaut, puis choisissez la racine de cette branche dans **Settings → Pages**. Chaque visiteur ajoute sa propre clé dans son navigateur.

## Données et confidentialité

- En mode local, les données n'existent que dans ce navigateur ; effacer les données du site les supprime.
- Si Firebase est fourni par l'environnement hôte, l'application y enregistre les données.
- Les résultats sont des estimations IA et ne constituent pas un avis médical ou nutritionnel professionnel.
