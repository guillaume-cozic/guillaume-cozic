<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Guillaume Cozic — Product IA Engineer · PHP, Laravel, Symfony, TypeScript, LLM" src="assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://guillaume-cozic.github.io/guillaume-cozic/"><img alt="CV interactif" src="https://img.shields.io/badge/CV_interactif-guillaume--cozic.github.io-24508f?style=flat-square"></a>
  <a href="https://www.linkedin.com/in/guillaumecozic/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-guillaumecozic-24508f?style=flat-square"></a>
  <a href="https://www.malt.fr/profile/guillaumecozic"><img alt="Malt" src="https://img.shields.io/badge/Malt-freelance-b4531f?style=flat-square"></a>
  <a href="mailto:guillaume.cozic@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-guillaume.cozic%40gmail.com-1b1d22?style=flat-square"></a>
  <a href="https://www.zouritebnb.com"><img alt="ZouriteBnb" src="https://img.shields.io/badge/Site-www.zouritebnb.com-b4531f?style=flat-square"></a>
</p>

<p align="center">Le Pradet (83) · Var · disponible pour une mission freelance, remote ou sur site</p>

---

## Deux sujets de mission

- **L'IA dans votre logiciel.** Agents outillés, qualification par LLM, assistants branchés sur vos API. En production, cela veut dire un périmètre défini, un coût borné et un humain pour valider.
- **L'IA dans votre équipe.** Des specs partagées, des garde-fous dans le dépôt, une revue humaine : une méthode pour livrer plus vite avec des agents sans dégrader le code, y compris sur du legacy.

Les produits en démonstration, les rôles et les garde-fous sont sur [mon CV interactif](https://guillaume-cozic.github.io/guillaume-cozic/).

---

## Product IA Engineer, c'est quoi ?

> **Un Product Engineer est un développeur qui se sent responsable du résultat pour l'utilisateur, pas seulement du code livré.**
> Il comprend le besoin, participe à la décision de *quoi* construire, le construit de bout en bout, le met en production, observe l'usage réel — puis itère.

La différence avec un rôle de développeur « à la spec » tient en une question : *on a livré le ticket* ou *on a résolu le problème ?*

| | Développeur « à la spec » | Product Engineer |
|---|---|---|
| **Point de départ** | Un ticket rédigé par quelqu'un d'autre | Un problème utilisateur ou métier |
| **Question clé** | *Comment* le coder ? | *Pourquoi* le faire, et quelle est la plus petite unité qui valide l'hypothèse ? |
| **Périmètre** | Sa brique (back, front…) | De bout en bout : API, front, données, déploiement |
| **« Terminé » veut dire** | Mergé | En production, utilisé, mesuré |
| **Face au métier** | Exécute | Challenge, propose, arbitre la valeur contre le coût |

Pour tenir ce rôle sans s'épuiser, il faut un code qui accepte le changement : c'est là que l'architecture hexagonale et le TDD entrent en jeu.

Le « IA » de l'intitulé se place à deux endroits : dans la façon de construire, avec des agents qui spécifient, codent et testent sous contrôle, et dans le produit lui-même, avec des agents outillés, bornés et mesurés. L'IA va vite. Je fais en sorte qu'elle aille dans la bonne direction.

```mermaid
flowchart LR
    A["Comprendre<br/>le besoin"] --> B["Découper en la plus petite<br/>unité qui valide l'hypothèse"]
    B --> C["Construire<br/>en TDD"]
    C --> D["Livrer en<br/>production"]
    D --> E["Observer<br/>& écouter"]
    E --> A
```

---

## Ma façon de travailler

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pillars-dark.svg">
  <img alt="01 Challenger le besoin : découper en la plus petite unité qui valide l'hypothèse du besoin. 02 Livrer sans dette : architecture hexagonale + TDD, assistée par l'IA (Claude Code). 03 Itérer : chaque retour utilisateur devient une évolution, vite et en confiance grâce aux tests." src="assets/pillars-light.svg" width="100%">
</picture>

- **Découper**, c'est chercher la plus petite unité livrable avec laquelle on est capable de valider l'hypothèse du besoin. On livre, on observe, et seulement ensuite on décide d'aller plus loin.
- **Challenger**, c'est aussi savoir dire « pas chez nous » : chez IAD, j'ai identifié que des règles d'éligibilité appartenaient à l'équipe Mandats et je les lui ai redirigées, plutôt que de laisser fuir du contexte métier dans notre code.
- **Sans dette**, parce que le domaine reste pur et que les détails techniques sont des adapters : un pivot produit ne casse pas tout.

---

## L'IA au sein d'une équipe

Le métier définit le *quoi*, la technique le *comment*, et l'IA assiste chaque rôle sans en remplacer aucun. J'interviens à la charnière, comme product lead ou comme tech lead.

- **La spec avant le code** : une spec non validée par le métier n'entre pas en développement.
- **Un propriétaire par étape** : spécification, plan, tâches, implémentation. L'IA rédige ou propose, une personne nommée valide.
- **Trois niveaux de contrôle** : des checks déterministes d'abord, une IA qui relit l'IA ensuite, une revue humaine enfin, sur de petits diffs.
- **Le dépôt porte la méthode** : constitution, specs, skills et tests sont versionnés avec le code, pour que chaque personne et chaque agent applique les mêmes règles.
- **Sur du legacy, une bulle** : le nouveau code naît testé, à côté de l'existant, isolé par une couche anticorruption.

[Les rôles, les règles et les garde-fous en détail](https://guillaume-cozic.github.io/guillaume-cozic/#equipe)

---

## Projets phares

### Trois produits livrés avec des agents IA — novembre et décembre 2026
[Démonstrations animées sur le CV interactif](https://guillaume-cozic.github.io/guillaume-cozic/)

| Produit | Ce qu'il fait | L'IA dans le produit |
|---|---|---|
| **[Butterfly 360 · Support](https://guillaume-cozic.github.io/guillaume-cozic/#butterfly)** | Remplace la boîte email que dix personnes se partagent : chaque demande devient un ticket attribué, préparé et mesuré | Qualification par LLM, assistant branché sur l'API du LMS, validation humaine de chaque action |
| **[QA Runner](https://guillaume-cozic.github.io/guillaume-cozic/#qa-runner)** | Des agents jouent les scénarios de recette dans de vrais navigateurs et remontent chaque écart avec ses captures | Claude Code pilote le navigateur via Playwright MCP, dans un conteneur par campagne, avec des jetons dédiés et un proxy filtrant |
| **[Attelya](https://guillaume-cozic.github.io/guillaume-cozic/#attelya)** | L'artiste parle de son univers, un agent conçoit son site | Agent de conception intégré (SDK Anthropic), budget mensuel par artiste |

### ZouriteBnb — marketplace de location de logements
[Code](https://github.com/guillaume-cozic/zouritebnb) · [www.zouritebnb.com](https://www.zouritebnb.com) · projet personnel, 2026, en préproduction

Une plateforme type Airbnb pour l'île Rodrigues, conçue et développée seul, du modèle métier au déploiement.

| Produit — le pourquoi | Tech — le comment |
|---|---|
| Recherche sur carte avec filtres et dates | PHP 8.4 · Symfony · API Platform en architecture hexagonale |
| Réservation sur demande ou instantanée, calendrier de disponibilité | React 19 · Redux Toolkit · TypeScript · Vite |
| Paiement Stripe, annulation avec politique de remboursement | Tests unitaires, d'intégration, E2E et **de contrat OpenAPI** entre API et front |
| Avis croisés, messagerie, wishlist, co-hôtes | Tests de mutation (Infection), règles d'architecture (PHPArkitect) |
| Back-office admin, blog | Docker, déploiement Ansible, Symfony Messenger, JWT |

### Assistant conversationnel LLM — piloter un site par le chat
Projet personnel, 2026 · code privé

Un chat en langage naturel qui recherche et réserve un logement sur un site cible, via un LLM et des outils exposés en MCP.

| Produit — le pourquoi | Tech — le comment |
|---|---|
| Réserver sans quitter la conversation | Orchestrateur NestJS (Fastify) en architecture hexagonale, LangGraph |
| Brancher n'importe quel site sans toucher au cœur | Serveur MCP générique + « domain packs » (prompt, outils, guide) |
| Ne pas dépendre d'un fournisseur de LLM | Claude Agent SDK pour le POC, Ollama / vLLM auto-hébergé en cible — un simple adapter |
| Savoir si une nouvelle version répond mieux | Traces Langfuse, scoring LLM-as-judge, comparaison de runs d'évaluation |

---

## Stack

| | |
|---|---|
| **Back** | PHP 8 · Laravel · Symfony · API Platform · NestJS |
| **Front** | React · Redux · TypeScript |
| **Data** | PostgreSQL · MySQL · Elasticsearch · Redis |
| **Ops** | Docker · Ansible · Kong · GitHub Actions · Jenkins |
| **IA** | Claude Code · Claude Agent SDK · SDK Anthropic · LangGraph · MCP · Playwright MCP · Langfuse |
| **Méthodes** | TDD · DDD · CQRS · architecture hexagonale · spec-driven development (Spec Kit) |

---

## Parcours

| Période | Où | Côté produit | Côté tech |
|---|---|---|---|
| 2024 → déc. 2026 | **MaxiCoffee** | Onboarding / offboarding salariés automatisé, référentiel des sites, déclaration de pannes | Laravel, monolithe modulaire, CQRS, TDD |
| 2022 → 2023 | **IAD** | Diffusion d'annonces immobilières (Le Bon Coin, SeLoger) | Symfony, hexagonal + CQS à côté d'un legacy PHP 5.3, exports +20 à 30 % |
| 2019 → 2022 | **Teddilab** | E-learning aéronautique : licences, facturation, paiements | Laravel, bulle TDD sur un legacy sans tests, Kong, Elasticsearch |
| 2017 → 2018 | **Boostmyshop** | Repricing e-commerce, 40 M d'opérations par semaine | Lead technique, migration Laravel 4.2 → 5.6, DDD, CQRS |
| 2014 → 2017 | **Aicom** | 8 sites en production, 1,2 M de contacts emailing | Responsable technique, équipe de 3, 10 serveurs Linux |

Missions freelance : WellSail (NestJS, TDD outside-in), infosci (rapprochement bancaire), LMS indépendant (Ansible, CI/CD), formateur Laravel pour la Marine nationale.

Ingénieur informatique — ISEN Toulon (2008 – 2013).
