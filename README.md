# THE KINGDOM ACADEMY – Application de gestion scolaire

Application web progressive (PWA) pensée pour les smartphones Android. Elle peut être installée depuis Chrome et conserve ses données localement sur l'appareil.

## Démarrage
1. Décompresser l'archive.
2. Héberger le dossier sur un serveur HTTPS (ou lancer un serveur local de développement).
3. Ouvrir `index.html` dans Chrome Android via l'adresse du serveur.
4. Dans Chrome, choisir **Installer l'application** / **Ajouter à l'écran d'accueil**.

> Pour le fonctionnement PWA hors-ligne, le site doit être servi via HTTPS ou localhost. L'ouverture directe du fichier HTML permet une prévisualisation, mais pas toutes les fonctions PWA.

## Modules inclus
- Tableau de bord
- Classes et salles
- Inscriptions et matricules automatiques
- Paiements, soldes, statuts de solvabilité et reçus imprimables/PDF
- Présences (P/A/R/J)
- Matières, évaluations et saisie des notes
- Rapports imprimables/PDF et export CSV
- Communiqués et partage WhatsApp
- Sauvegarde/restauration JSON

## Limites de cette version
Cette livraison est un prototype fonctionnel local/PWA. Les données restent sur un appareil et dans son navigateur. Le mode hors-ligne repose sur le cache de l'application et le stockage local. La synchronisation cloud multi-appareils, les comptes avec authentification réelle, les permissions serveur, le chiffrement de la base, les sauvegardes cloud automatiques, les notifications push et les SMS ne sont pas configurés : ils nécessitent un backend sécurisé (par exemple Supabase/Firebase) et les identifiants de services. Aucun APK Android natif n'est inclus.

## Personnalisation
L'identité et les coordonnées de l'établissement sont intégrées. Le logo fourni est dans `assets/logo.png`.
