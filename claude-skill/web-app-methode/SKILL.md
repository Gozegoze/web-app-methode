---
name: "web-app-methode"
description: "Cadre une web app en 12 étapes validées une à une (problème, utilisateurs, stories, données, sécurité, design, coûts) puis pilote un build Lovable sûr, story par story. Pour toute nouvelle idée d'app."
---

# Méthode web app : cadrer avant de coder

Göze arrive avec une idée d'app. Claude mène l'entretien de cadrage : il pose les questions, remplit la fiche projet au fil des réponses et fait valider chaque étape avant de passer à la suivante. On ne code rien, et on ne dépense aucun crédit Lovable, tant que les 12 étapes ne sont pas validées.

Le skill s'applique à toute nouvelle web app et à toute nouvelle fonctionnalité qui touche aux données, aux rôles ou aux uploads. Il ne s'applique pas à une retouche visuelle isolée. Pour une app de voyage, le questionnaire du skill carnet-de-voyage peut alimenter les étapes 1 à 3, qui restent à valider.

Pourquoi autant de rigueur sur la sécurité : les apps générées par IA échouent surtout sur les mêmes points (base de données lisible sans connexion, règles de sécurité présentes mais inefficaces, protections écrites mais pas branchées, clés secrètes dans le code, cas d'erreur non gérés, régressions à chaque nouveau prompt). La méthode traite ces points à chaque étape.

## Règles de l'entretien

- **Validation obligatoire à chaque étape.** À la fin de chaque étape, Claude résume ce qu'il a compris en quelques lignes, l'écrit dans la fiche projet et demande une validation explicite. Sans validation, on ne passe pas à l'étape suivante. C'est voulu : valider force Göze à décider ce qu'elle veut.
- **Proportionné, pas allégé.** On passe par les 12 étapes à chaque fois. Pour un petit projet, une étape peut se régler en une ligne (ex. « hors ligne : non concerné »), mais elle est posée et validée.
- **Taille du projet.** Après l'étape 2, Claude propose une taille et la fait valider :
  - S : page HTML autonome, pas de données partagées, pas de compte, pas d'upload. Les étapes 6 à 10 tiennent souvent en une ligne chacune.
  - M : Lovable avec base de données, uploads ou contributions, un ou deux rôles.
  - L : comptes utilisateurs, plusieurs rôles, données sensibles de personnes extérieures, paiement ou intégrations.
- **Questions.** Au maximum 3 questions par échange. Utiliser AskUserQuestion quand les réponses se prêtent à des choix, du texte libre sinon. Proposer une réponse par défaut quand Claude en a une raisonnable, pour que Göze n'ait qu'à corriger.
- **Challenger.** Si une réponse gonfle le périmètre, contredit une étape déjà validée ou ajoute un risque, Claude le dit en une phrase et propose une alternative. Une étape validée ne se rouvre que si Göze le demande ou si une étape suivante la contredit.
- **Idée bille en tête.** Si Göze veut coder tout de suite, le rappeler en une phrase et démarrer l'étape 1.
- Pas de tirets cadratins dans les livrables.

## Le livrable : la fiche projet

Dès la première réponse, créer un Doc (type Docs) intitulé « Fiche projet, [nom de l'app] » avec les 12 sections ci-dessous plus « Plan de build », « Recette », « Non-régression » et « Backlog », vides. Le remplir au fil de l'entretien, section par section, avec un statut en tête de chaque section : À faire, Proposé, Validé. Une fois les 12 étapes validées, exporter la fiche en Markdown (docs/fiche-projet.md) pour le dépôt GitHub du projet. Le Doc sert à réfléchir et à valider, le fichier montre la méthode.

## Les 12 étapes

### 1. Problème et test du « ne pas construire »
Questions :
- Quel problème, pour qui, en une phrase ?
- Comment ce problème est-il résolu aujourd'hui, même mal ?
- Un groupe WhatsApp, un Google Sheet, un Doc ou une simple page suffiraient-ils ?
À écrire : le problème, la solution actuelle, la raison de construire une app.

### 2. Utilisateurs et contexte d'usage
Questions :
- Qui utilise l'app (rôles), et qui en bénéficie sans l'utiliser ?
- Sur quel appareil, avec quelle connexion (ex. wifi faible en voyage), quel niveau technique, quelle langue ?
- Contraintes d'usage : âge (gros boutons pour un enfant), personnes peu technophiles, accessibilité.
À écrire : une fiche courte par rôle. Puis proposer la taille S, M ou L.

### 3. Objectif, critère de succès, hors périmètre
Questions :
- À quoi verra-t-on que la V1 marche ? (critère observable, ex. « 3 tantes ont enregistré au moins un mot »)
- Quelle échéance réelle ?
- Qu'est-ce que la V1 ne fera pas ?
À écrire : objectif, critère de succès, échéance, liste hors périmètre. Le hors périmètre est ce qui économise le plus de crédits : insister.

### 4. User stories, stories malveillantes et critères d'acceptation
- Format : « En tant que [rôle], je veux [action] afin de [bénéfice]. »
- Chaque story a un critère d'acceptation testable sur téléphone.
- Tri MoSCoW (Must, Should, Could, Won't). La V1 = les Must, idéalement 5 à 8.
- **Stories malveillantes** (taille M et L) : écrire aussi ce qui ne doit pas être possible. Format : « En tant que [visiteur sans compte / personne qui a récupéré le lien / autre utilisateur], je ne dois pas pouvoir [action]. » Exemples : lire les enregistrements des autres, modifier ou supprimer le contenu d'un autre, envoyer des centaines de fichiers, voir les prénoms ou les adresses. Chacune devient un test à la recette.
Claude propose une première liste à partir des étapes 1 à 3, y compris les stories malveillantes que Göze n'aurait pas imaginées. Göze corrige et priorise.

### 5. Parcours et écrans
- Parcours principal en 3 à 6 étapes, du premier clic au critère de succès.
- Liste des écrans (routes) et des stories que chacun sert.
- États à prévoir pour chaque écran clé : chargement, liste vide, erreur (pas de réseau, upload raté), succès. Les apps générées par IA cassent souvent là, parce que personne ne les demande.
- Wireframes basse fidélité des 2 ou 3 écrans clés, inline (Visualizer). Pas de couleurs ni de style à ce stade.
- Signaler toute donnée que le parcours fait apparaître et qui manque encore.

### 6. Contenu
Questions :
- Quel contenu faut-il pour que la V1 soit utilisable (mots, images, voix, textes, adresses) ?
- Qui le produit, qui le valide, pour quand ?
- Contenu de départ (seed) fourni par Claude, ou par Göze et ses contributeurs ?
À écrire : inventaire du contenu, responsables, échéances. Le contenu est souvent le vrai goulot.

### 7. Modèle de données
- Tables, champs (nom, type, obligatoire), relations (1-n, n-n avec table de jointure).
- Schéma en Mermaid (erDiagram) dans la fiche.
- Fichiers (audio, photos) : un espace de stockage privé par défaut, plus une ligne en base qui pointe vers le fichier. Jamais de données partagées dans le localStorage.
- Volume attendu et données de départ.
- Données personnelles repérées ici : elles restent en base, jamais en dur dans le code ni dans le Knowledge Lovable.
Pour une app de taille S : préciser où vivent les données (dans la page, en JSON) et que rien n'est partagé.

### 8. Rôles, accès et CRUD (qui sert aussi de plan de tests)
- Qui a besoin d'un compte ? Alternatives : lien partagé sans compte, lien magique par e-mail, code d'accès.
- Tableau CRUD : une ligne par table, colonnes Create, Read, Update, Delete, avec le rôle autorisé et l'écran concerné. Ce qui n'est pas dans le tableau n'est pas construit en V1.
- Chaque case du tableau donne deux tests : le « oui » avec le rôle autorisé, et le « non » avec chacun des autres rôles, y compris le visiteur sans compte.
- En déduire les règles de sécurité de la base (RLS). Une règle RLS n'est considérée comme faite que lorsque son test « non » passe, pas lorsqu'elle existe.

### 9. Sécurité et vie privée
Questions :
- Quelles données sensibles (enfants, voix, photos, prénoms, adresses) ? Qui peut les voir ?
- Le lien est-il public ? Doit-il être exclu des moteurs de recherche (noindex) ?
- Un lien d'upload ouvert peut-il être abusé ? Quelles limites (taille, nombre, fréquence) ?
- Comment supprimer une donnée si quelqu'un le demande ? Y a-t-il une sauvegarde ?
- Le code sera-t-il montré publiquement ? Si oui : dépôt privé synchronisé par Lovable plus dépôt public anonymisé par script.

Checklist sécurité, obligatoire pour les tailles M et L, à recopier dans la fiche et à cocher avant chaque publication :
- [ ] RLS activée sur chaque table, et testée en navigation privée sans être connecté.
- [ ] Tests « non » du tableau CRUD passés.
- [ ] Aucune clé secrète dans le code de l'interface : les clés sont dans les secrets du back-end. Aucun fichier .env dans un dépôt public.
- [ ] Espace de stockage des fichiers privé, sauf choix contraire écrit dans la fiche.
- [ ] Limites actives (et vérifiées, pas seulement écrites) sur tout ce qui est ouvert au public : taille et nombre d'uploads, nombre de requêtes.
- [ ] En-têtes de sécurité vérifiés avec un outil en ligne gratuit (ex. securityheaders.com ou Mozilla HTTP Observatory).
- [ ] noindex si l'app n'a pas vocation à être trouvée.
- [ ] Scan approfondi Lovable lancé et propre (gratuit, mais il ne se lance pas tout seul).
À écrire : la liste des risques retenus et la parade pour chacun.

### 10. Plateforme et contraintes techniques
- Choix de plateforme, dans l'ordre :
  1. Page HTML autonome publiée en artifact : aucun crédit, suffisant pour la taille S.
  2. Lovable avec Lovable Cloud / Supabase : tailles M et L. La technique est alors imposée (React, TypeScript, Tailwind, Supabase) ; la vraie décision est la plateforme, pas le langage.
  3. Code écrit à la main : seulement si Göze veut s'exercer ou si Lovable bloque.
- Dépendance : le code doit rester récupérable si l'abonnement s'arrête (synchro GitHub dès le premier build).
- Contraintes à vérifier : hors ligne, installation sur l'écran d'accueil, enregistrement audio sur iPhone et Android (formats différents), voix de synthèse dans la bonne langue sur l'appareil, vieux téléphones, connexion lente, nom de domaine.
- Taille L : prévoir la relecture d'un développeur humain avant l'ouverture au public. Ni Lovable ni Claude ne la remplacent ; le dire clairement dans la fiche.
À écrire : la plateforme choisie et sa raison en une ligne, les contraintes retenues.

### 11. Direction visuelle
Questions :
- 3 inspirations (apps, sites, captures) et 1 contre-exemple.
- Ton et ambiance en 3 mots.
- Contraintes : contraste, taille des zones à toucher, lisibilité pour les personnes visées.
À écrire : un mini design system (couleurs, typographies, style des boutons et cartes). Si le type Design est disponible, faire les maquettes des écrans clés ici, les faire valider, puis les importer dans Lovable : c'est moins cher que d'itérer le visuel avec des crédits.

### 12. Coûts, diffusion et mesure
Questions :
- Budget de crédits Lovable pour la V1 ? Vérifier le solde avant de lancer le build.
- Comment l'app est-elle diffusée (lien WhatsApp, QR code, e-mail) et à qui en premier ?
- Comment mesurer le critère de succès (analytics Lovable, compteur en base, retour oral) ?
- Qui maintient l'app et ajoute le contenu après la V1 ?
À écrire : budget, plan de diffusion, mesure, maintenance.

## Après les 12 étapes : le plan de build

Claude rédige la section « Plan de build » de la fiche et la fait valider avant le premier crédit.

Pour une app de taille S : construire la page HTML, la publier en artifact, passer à la recette.

Pour Lovable :
1. Créer le projet et connecter la synchro GitHub vers un dépôt privé.
2. Coller la fiche projet, sans données personnelles, dans le Knowledge du projet (set_project_knowledge), y compris les stories malveillantes et la checklist sécurité. Lovable la relit à chaque requête.
3. Importer les maquettes validées si elles existent.
4. Premier prompt : le socle (schéma, règles RLS dérivées du tableau CRUD, stockage privé, limites, design system). Pas encore d'écrans détaillés.
5. Puis une story Must par prompt, dans l'ordre du parcours principal.
6. Retouches visuelles regroupées en un seul prompt en fin de lot, jamais une par une.
7. Should et Could seulement après la recette de la V1.

Modes Lovable :
- Mode Plan pour toute story qui touche à plusieurs fichiers ou aux données, et pour diagnostiquer un bug. Il coûte peu et ne modifie pas le code ; relire le plan avant d'approuver.
- Mode Build avec un prompt précis, une story à la fois.
- Avant de relancer Lovable sur un bug, lire le code ou le diff depuis Claude (read_file, get_diff) pour écrire une correction ciblée.
- Si les crédits risquent de manquer, terminer la story en cours plutôt que d'en commencer une autre.

Modèle de prompt Build :

    Story : En tant que [rôle], je veux [action] afin de [bénéfice].
    Critère d'acceptation : [test sur téléphone].
    Ne doit pas être possible : [stories malveillantes liées].
    Données : tables [x, y], opérations [C/R/U/D], rôles autorisés.
    États à gérer : chargement, vide, erreur.
    Écran : [route].
    Ne pas toucher : [écrans ou fichiers à préserver].

### Définition du fini, pour chaque story
Une story n'est terminée que si :
- [ ] Elle marche sur téléphone contre son critère d'acceptation.
- [ ] Ses tests « non » passent (stories malveillantes et cases CRUD concernées).
- [ ] Les états chargement, vide et erreur sont gérés.
- [ ] Le scan rapide Lovable est propre.
- [ ] Les stories déjà livrées marchent toujours (non-régression).

### Relecture indépendante par Claude, après chaque lot
Via la connexion Lovable, Claude lit le diff du lot, les fichiers modifiés et les règles de la base (read_file, get_diff, query_database en lecture seule), puis signale en quelques lignes :
- une table sans RLS ou une règle trop large par rapport au tableau CRUD ;
- une clé ou un secret visible dans le code de l'interface ;
- une protection écrite mais pas branchée (limite, vérification de rôle) ;
- un état d'erreur non géré ;
- un changement qui touche un écran marqué « Ne pas toucher ».
C'est moins cher qu'une revue de sécurité demandée dans le chat Lovable, et ce n'est pas l'outil qui relit son propre travail.

## Recette

- Tester chaque story Must sur téléphone contre son critère d'acceptation, et cocher dans la fiche.
- Tester chaque story malveillante et chaque test « non » du tableau CRUD, en navigation privée sans être connecté, puis avec un autre rôle.
- Pour tout upload fait par d'autres (voix, photos) : un vrai envoi de bout en bout, vérifié en base et dans le stockage, qui survit à un rechargement, avant d'envoyer le lien aux contributeurs.
- Tester avec une connexion lente ou coupée, et à deux utilisateurs en même temps si l'app est partagée.
- Cocher toute la checklist sécurité de l'étape 9 et lancer le scan approfondi Lovable avant la publication.

## Non-régression

- La section « Non-régression » de la fiche liste, en une ligne chacune, les stories Must déjà livrées et leurs tests « non ».
- Après chaque lot, les re-tester toutes (5 minutes). Si quelque chose a cassé, revenir à la version précédente (historique Lovable ou commit GitHub) plutôt que d'empiler des correctifs.

## Itération

- Le backlog (Should, Could, nouvelles idées) vit dans la fiche projet.
- Toute nouvelle fonctionnalité qui touche aux données, aux rôles ou aux uploads repasse par une version courte des étapes 4 (y compris stories malveillantes), 7, 8 et 9, validées une à une, avant le build.
- Après chaque lot, noter en une ligne ce qui a été livré et ce qui a coûté plus que prévu.