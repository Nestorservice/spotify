# Spotify-inspired audio player

Prototype mobile indépendant inspiré d’une interface de streaming musical. C’est un projet React Native, sans affiliation avec Spotify ni accès annoncé à son catalogue. L’application initialise un lecteur avec une piste de démonstration et conserve l’état de lecture et la progression. La navigation comprend un écran lecteur distinct.

## Démarrage local

Préparez [l’environnement React Native](https://reactnative.dev/docs/set-up-your-environment) avec Node.js 22.11 ou ultérieur et Android Studio pour Android. Depuis la racine :

```sh
npm ci
npm start
```

Dans un second terminal, utilisez `npm run android`. Le dépôt contient aussi une cible iOS (`npm run ios`), qui nécessite macOS, Xcode et les dépendances CocoaPods. Les dépendances comprennent Firebase et Supabase ; ce guide ne couvre pas le fonctionnement complet ni la configuration de ces services. Le build natif n’a pas été testé pendant cette mise à jour documentaire.
