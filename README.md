# web-app-methode

**Cadrer avant de coder : une méthode pour construire des web apps avec l'IA sans sacrifier la sécurité ni la fiabilité.**

*English summary below.*

## Pourquoi

En deux jours, j'ai construit deux web apps avec Claude et Lovable : un imagier sonore en turc pour ma fille ([Tekrarla](https://github.com/Gozegoze/Tekrarla)) et une app compagnon de voyage ([trip-companion](https://github.com/Gozegoze/trip-companion)). Elles marchent. Mais je suis partie « bille en tête », en faisant exactement ce que ma formation de développeuse web au Wagon m'avait appris à éviter : pas d'objectif écrit, pas de user stories, pas de schéma de données, pas de CRUD. Résultat : des crédits brûlés en retouches, des fonctionnalités à moitié finies quand les crédits se sont épuisés, et un incident d'enregistrements perdus.

En parallèle, les analyses publiées sur les apps « vibe codées » convergent toutes vers les mêmes défauts : bases de données lisibles sans connexion, règles de sécurité présentes mais inefficaces, protections écrites mais jamais branchées, clés secrètes dans le code, cas d'erreur ignorés, régressions à chaque nouveau prompt.

Ce dépôt est ma réponse : une méthode qui remet la rigueur produit et technique **avant** la génération de code, et qui fait de l'IA un exécutant cadré plutôt qu'un pilote.

## Les principes

1. **Rien n'est construit avant que le cadrage soit validé.** Le cadrage se fait en conversation, là où il ne coûte rien. L'outil de génération exécute un plan déjà décidé.
2. **Validation obligatoire à chaque étape.** Pas pour la forme : valider force à décider ce qu'on veut vraiment.
3. **Proportionné, pas allégé.** Les 12 étapes sont toujours posées. Pour un petit projet, certaines se règlent en une ligne.
4. **On écrit aussi ce qui ne doit pas être possible.** Les « stories malveillantes » (ce qu'un visiteur sans compte ou un autre utilisateur ne doit pas pouvoir faire) deviennent des tests.
5. **Une protection n'existe que si son test « non » passe.** Une règle de sécurité présente mais non vérifiée ne compte pas.
6. **L'outil ne relit pas son propre travail.** Une relecture indépendante suit chaque lot de développement.

## Les 12 étapes du cadrage

| # | Étape | Question clé |
|---|---|---|
| 1 | Problème et test du « ne pas construire » | Un outil existant suffirait-il ? |
| 2 | Utilisateurs et contexte d'usage | Qui, sur quel appareil, avec quelle connexion, quel niveau technique ? |
| 3 | Objectif, critère de succès, hors périmètre | À quoi verra-t-on que la V1 marche ? Que ne fera-t-elle pas ? |
| 4 | User stories et stories malveillantes | Qu'est-ce qui est Must ? Qu'est-ce qui ne doit jamais être possible ? |
| 5 | Parcours et écrans | Du premier clic au succès, avec les états chargement, vide et erreur |
| 6 | Contenu | Qui produit le contenu, et pour quand ? |
| 7 | Modèle de données | Tables, relations, fichiers, données personnelles |
| 8 | Rôles, accès et CRUD | Qui peut faire quoi ? Chaque case donne un test « oui » et un test « non » |
| 9 | Sécurité et vie privée | Checklist à cocher avant chaque publication |
| 10 | Plateforme et contraintes techniques | Page statique, Lovable ou code à la main ? Quelles dépendances ? |
| 11 | Direction visuelle | Inspirations, contre-exemple, mini design system |
| 12 | Coûts, diffusion et mesure | Budget, plan de diffusion, mesure du succès, maintenance |

Le livrable est une **fiche projet** remplie au fil de l'entretien, puis versionnée dans le dépôt du projet (`docs/fiche-projet.md`).

## Contenu du dépôt

| Chemin | Rôle |
|---|---|
| [`claude-skill/web-app-methode/SKILL.md`](claude-skill/web-app-methode/SKILL.md) | La méthode complète, sous forme de skill Claude : l'entretien de cadrage, le plan de build, la définition du fini, la recette, la non-régression |
| [`lovable-skill/build-methodique/SKILL.md`](lovable-skill/build-methodique/SKILL.md) | La version courte installée côté Lovable : les règles que l'agent de génération applique à chaque demande (périmètre, sécurité, fiabilité, compte rendu avec tests) |

Les deux couches se répondent : Claude cadre, relit et teste ; Lovable exécute une story à la fois, dans les limites de la fiche projet.

## Ce que la méthode ne prétend pas faire

Pour une app qui gère des comptes, des paiements ou des données sensibles de personnes extérieures, ni l'IA de cadrage ni l'outil de génération ne remplacent la relecture d'un développeur avant l'ouverture au public. La méthode le dit explicitement à l'étape 10.

## Sources sur la sécurité des apps générées par IA

- [Lovable, documentation sur les scans de sécurité](https://docs.lovable.dev/features/security)
- [Cybernews, analyse de près de 160 000 projets Lovable](https://cybernews.com/security/lovable-ai-apps-expose-personal-information/)
- [Superblocks, explication de la faille CVE-2025-48757](https://www.superblocks.com/blog/lovable-vulnerabilities)
- [Cloud Security Alliance, note de recherche sur la sécurité du code généré par IA (mars 2026)](https://labs.cloudsecurityalliance.org/wp-content/uploads/2026/03/CSA_research_note_AI_generated_code_security_vibe_coding_20260331-csa-styled.pdf)

---

## English summary

**Scope before code: a method for building web apps with AI without trading away security or reliability.**

After shipping two AI-built web apps in two days and skipping every planning step I learned at Le Wagon, I turned the lessons into a reusable method. It runs as a 12-step scoping interview (problem, users, success criteria, user stories and "abuse stories", flows, content, data model, CRUD and roles, security checklist, platform, visual direction, costs and measurement), with explicit sign-off at each step and a project brief as the deliverable. Nothing is generated until the brief is approved.

The build then goes one story at a time, with a definition of done that requires negative tests to pass (what must *not* be possible), an independent review after each batch, and a regression check. The repo contains the full Claude skill and the short rule set installed on the Lovable side.

Author: [Göze Kaçmaz](https://www.linkedin.com/in/gozekacmaz)
