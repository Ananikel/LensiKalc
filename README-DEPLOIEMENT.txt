LENSIKALC 3.1 — Pack statique Vercel — 29 novembre 2026

DÉPLOIEMENT
1. Ouvrir https://vercel.com/drop et importer le ZIP complet.
2. Vérifier la page racine et /application/index.html.
3. L’étude de cas est accessible dans /case-study/.
4. Chrome Android : installer la PWA depuis l’URL HTTPS, fermer/réouvrir puis tester hors ligne.
5. Tester l’import CSV, le guide FR/EN, les reçus et les factures en PDF.

STRUCTURE
index.html                  Redirection vers l’application
application/                Application PWA (statique, localStorage)
case-study/                 Présentation bilingue et illustrations

Aucun backend, aucune base de données, aucune API tierce pour les calculs.
Les documents et historiques sont stockés localement par navigateur et non synchronisés.
Sauvegarder régulièrement via export. Les brouillons non enregistrés sont perdus lors de la fermeture.
Les factures/devis sont des documents commerciaux simplifiés, non une solution de conformité fiscale certifiée.

PWA : manifest et service worker versionnés. Installation et mode hors ligne à valider en HTTPS réel.

IMPRESSION FACTURES, DEVIS ET RECUS
- Le chemin file:///... est un pied de page generé par Chrome lors de l'impression locale, et non du texte insere par LensiKalc.
- Apres deploiement, Chrome peut afficher l'URL du site a la place si les en-tetes et pieds de page sont actives.
- La feuille de style definit maintenant @page avec des marges nulles et des marges internes pour le document.
- Avant Enregistrer au format PDF, verifiez aussi que 'En-tetes et pieds de page' est desactive dans Plus de parametres du dialogue d'impression Chrome.
- Les documents ne montrent plus le chemin local dans le contenu imprime par LensiKalc.
