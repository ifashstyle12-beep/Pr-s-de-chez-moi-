# État du développement — Près de chez Moi

Dernière revue : 7 décembre 2026  
Dépôt : `ifashstyle12-beep/Pr-s-de-chez-moi-`  
Branche : `main`

## Éléments présents dans l'archive

- Page d'accueil et catalogue de logements.
- Filtres par ville, quartier, budget et type de sanitaires.
- Affichage du coût d'entrée annoncé.
- Fiches de détail, favoris stockés localement et demandes de visite.
- Soumission d'annonces en attente de modération.
- Signalements et demandes de séjour.
- Géolocalisation « Autour de moi » et coordonnées GPS des annonces.
- Manifest et service worker pour l'installation PWA.
- Modules de connexion/inscription Wix et vérification CAPTCHA.

## Corrections appliquées pendant la reprise

- Le formulaire d'inscription exige maintenant un mot de passe d'au moins 12 caractères (au lieu de 8 chiffres).
- Les messages d'erreur retournés par l'authentification sont échappés avant affichage HTML afin de limiter les injections dans le panneau de connexion.

## À terminer avant une mise en production

1. **Sécurité des collections Wix** : vérifier les permissions réelles des collections `logements`, `residences`, `soumissions-annonces`, `demandes-visite`, `signalements` et `demandes-sejour`. Les écritures publiques doivent être limitées au strict nécessaire et validées côté serveur.
2. **Modération** : créer un espace d'administration protégé par rôle Wix, avec validation/refus des annonces, gestion des signalements et journal des actions. Aucun mot de passe administrateur ne doit être codé dans le navigateur.
3. **Authentification** : tester inscription, vérification e-mail, connexion, session persistante, déconnexion et récupération de mot de passe sur le site publié. Vérifier la politique de mot de passe effective dans Wix.
4. **Demandes de visite et de séjour** : vérifier les champs requis, anti-spam, consentement, notifications et traitement par l'équipe.
5. **Annonces** : valider les URL des photos/vidéos côté serveur, les formats, les coordonnées GPS, les plafonds de frais et la preuve de mandat/propriété.
6. **Favoris** : proposer une synchronisation au compte membre; le stockage actuel est local au navigateur.
7. **Géolocalisation** : tester les autorisations refusées, annonces sans coordonnées, rayon et calcul des distances.
8. **PWA** : tester installation, fonctionnement hors ligne, mise à jour du cache et icônes sur Android.
9. **Conformité et contenu** : ajouter/valider politique de confidentialité, conditions d'utilisation, règles de publication, conservation des données et contact de réclamation.
10. **Tests de bout en bout** : réaliser des essais avec un compte visiteur, un compte membre, un annonceur et un administrateur avant d'ouvrir au public.

## Limites connues de cette archive

Ce dépôt contient une copie de fichiers front-end et des modules client. Il ne prouve pas que les collections, permissions, fonctions backend, notifications ou rôles d'administration sont correctement configurés dans Wix. Une mise à jour GitHub ne publie pas automatiquement le site Wix.

## Statut

- [x] Audit initial du dépôt et des modules client.
- [x] Renforcement initial de la règle de mot de passe côté formulaire.
- [ ] Audit des permissions Wix et des fonctions backend.
- [ ] Création de l'espace d'administration sécurisé.
- [ ] Tests d'authentification et de parcours utilisateur.
- [ ] Vérification de la publication et des tests sur le site en ligne.
