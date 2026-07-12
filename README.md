# Wingo — Anglais en poche

PWA statique d’apprentissage du vocabulaire anglais, conçue pour fonctionner hors connexion après la première visite. Aucun compte, serveur ou framework n’est nécessaire.

## Tester localement

Un service worker exige HTTP(S) :

```sh
python3 -m http.server 8080
```

Ouvrir ensuite `http://localhost:8080`.

## Publier sur GitHub Pages

Pousser ces fichiers à la racine d’un dépôt GitHub, puis dans **Settings → Pages**, choisir **Deploy from a branch**, la branche `main` et le dossier `/ (root)`. Tous les chemins sont relatifs : l’app fonctionne aussi dans un sous-chemin GitHub Pages.

## Ajouter une liste

Dans l’app, toucher **Ajouter une liste** et choisir un fichier JSON. La liste est stockée sur l’appareil et reste disponible hors connexion.

```json
{
  "title": "Les couleurs",
  "emoji": "🎨",
  "color": "#fdf2f8",
  "words": [
    { "fr": "rouge", "en": ["red"], "image": "🔴" },
    { "fr": "bleu", "en": ["blue"], "image": "🔵" }
  ]
}
```

`en` accepte plusieurs réponses équivalentes. `image` peut être un emoji, ce qui évite tout téléchargement et fonctionne sur tous les écrans.

## Compatibilité

Le code utilise du JavaScript classique (sans modules), des assets locaux et des mises en page adaptatives. Il vise les petits écrans à partir de 320 px, dont l’iPhone 5s. Sur iOS, installer avec **Partager → Sur l’écran d’accueil**. Le mode hors connexion dépend du support des service workers (iOS 11.3+ et navigateurs modernes).
