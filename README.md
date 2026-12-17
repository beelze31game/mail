# CraftMail V2
Site statique inspiré de la structure RDV : coffre, accueil, onglets, assistant Steve, verrouillage après 5 minutes. Aucun service externe. HTTPS requis pour Web Crypto.

## Installation
Décompresser le ZIP dans le dépôt mail (racine). Settings > Pages > Deploy from a branch > main > / (root). Ouvrir https://beelze31game.github.io/mail/ . Au premier lancement, choisir une phrase secrète forte, ajouter le premier contact dans Atelier, puis exporter contacts.enc depuis Accueil. Remplacer le fichier contacts.enc dans GitHub et attendre le déploiement. Ne jamais publier le fichier de préparation privé ni une liste en clair. Le fichier initial est vide volontairement.

## Mise à jour
Ouvrir le coffre publié, modifier les contacts, exporter contacts.enc, remplacer ce fichier sur GitHub. Recharger le site sur les autres appareils. Pas de synchronisation automatique des brouillons ; éviter les modifications simultanées. Conserver une copie du coffre et la phrase secrète séparément. Les brouillons non exportés disparaissent au verrouillage. Aucun mécanisme de récupération du mot de passe. AES-256-GCM, PBKDF2-SHA256 600000 itérations, sel et IV aléatoires. Le code est public ; une phrase faible ou un code compromis peut exposer les données. Ne jamais remplacer contacts.enc par le fichier initial lors d'une mise à jour du code.
