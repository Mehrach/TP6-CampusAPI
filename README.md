# TP6 — CampusAPI

Application mobile Expo / React Native de gestion d'événements, avec une API Node.js de démonstration.

## Structure

- CampusAPI-mobile : application Expo Router.
- CampusAPI-server : serveur de démonstration et fichiers du TP.

## Démarrage

Prérequis : Node.js, npm et Expo Go pour un test sur téléphone.

1. Dans CampusAPI-server, lancer `node serveur.mjs` (port 3000).
2. Dans CampusAPI-mobile, installer les dépendances avec `npm ci`.
3. Créer CampusAPI-mobile/.env avec `EXPO_PUBLIC_API_URL=http://ADRESSE_DU_SERVEUR:3000`.
4. Lancer `npx expo start` depuis CampusAPI-mobile et ouvrir Expo Go ou le navigateur.

Sur téléphone, utiliser l'adresse locale du PC et le même réseau Wi-Fi.
Sur émulateur Android, utiliser `10.0.2.2`. En Web, CORS autorise `http://localhost:8081`.

Le serveur est en mémoire : les données sont réinitialisées au redémarrage.

## Tests

Les tests API se lancent avec `node test-api.mjs` dans CampusAPI-server.
Scénario Web vérifié : ajout, réservation, suppression et validation.
La lecture initiale a aussi été observée sur téléphone avec Expo Go.