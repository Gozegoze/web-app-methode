---
name: build-methodique
description: Règles de build pour toute demande de fonctionnalité, de changement de données, de rôles ou d'upload dans les projets de cet espace. Une story à la fois, sécurité vérifiée, pas de hors périmètre.
---

# Build méthodique

Les projets de cet espace sont cadrés en amont. La fiche projet (objectif, user stories, stories malveillantes, schéma de données, tableau CRUD, checklist sécurité) est dans le Knowledge du projet. Elle fait référence.

## Périmètre
- Implémenter uniquement la story demandée dans le message. Ne pas ajouter de fonctionnalité, d'écran ou de champ qui n'est pas dans la fiche projet.
- Ne pas modifier les écrans ou fichiers listés dans « Ne pas toucher ».
- Si la demande contredit la fiche projet ou en sort, le signaler et demander avant de coder.
- Si la demande touche plusieurs fichiers ou le modèle de données, recommander de passer en mode Plan avant d'écrire du code.

## Sécurité (obligatoire)
- RLS activée sur chaque table, avec des règles dérivées du tableau CRUD de la fiche : seuls les rôles listés ont accès à chaque opération. Jamais de règle « true » ou ouverte à tous sans que la fiche le prévoie.
- Aucune clé secrète dans le code de l'interface. Les clés vont dans les secrets du back-end. Jamais la clé service_role côté client.
- Espaces de stockage de fichiers privés par défaut, accès par URL signée, sauf mention contraire dans la fiche.
- Tout ce qui est ouvert au public (upload, formulaire, envoi) a des limites réellement branchées : taille et type de fichier, nombre d'envois. Une limite écrite mais non reliée ne compte pas.
- Pas de données personnelles (prénoms, adresses, voix) en dur dans le code : elles vivent en base.

## Fiabilité
- Chaque écran touché gère les états chargement, liste vide, erreur (pas de réseau, upload raté) et succès, avec un message clair pour l'utilisateur.
- Mobile d'abord : zones tactiles larges, test mental sur un petit écran.
- Ne pas casser les stories déjà livrées. Si un changement les affecte, le dire.

## Compte rendu à la fin de chaque réponse
Terminer par une courte liste :
1. Ce qui a été fait (fichiers et tables touchés).
2. Les règles RLS et limites ajoutées ou modifiées.
3. Les tests à faire sur téléphone : le test « oui » de la story et les tests « non » (visiteur sans compte, autre rôle) des stories malveillantes concernées.
4. Ce qui reste à faire ou les doutes éventuels.
