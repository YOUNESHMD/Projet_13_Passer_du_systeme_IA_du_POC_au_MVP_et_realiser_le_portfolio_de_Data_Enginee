# Puls-Events — Préparation du passage du POC RAG au MVP cloud

Projet de fin de parcours Data Engineer OpenClassrooms consacré au cadrage technique et budgétaire de l’évolution de Puls-Events, un chatbot de recommandation d’événements culturels.

- **Projet :** P13 — Passez votre système IA du POC au MVP et réalisez votre portfolio
- **POC de référence :** [P11 — Concevez et déployez un système RAG](https://github.com/YOUNESHMD/Projet_11_conception-et-deploiement-systeme_RAG)
- **Fournisseur cloud retenu pour l’architecture cible :** Google Cloud
- **Nature du travail :** étude de conception, architecture cible, planification et estimation FinOps

## Documents du projet

- [Rapport de gestion de projet](docs/Hamdani_Younes_1_rapport_gestion_projet_122026.pdf)
- [Présentation du projet](docs/Hamdani_Younes_2_support_presentation_122026.pptx)


- assets/P13_architecture_cloud.png
- assets/P13_architecture_logique.png


## Contexte et objectif

Le POC P11 recommande des événements culturels à partir des données OpenAgenda de Toulouse. Il s’appuie sur Python, Streamlit, LangChain, FAISS et l’API Mistral.

L’objectif du P13 est de préparer son évolution vers un MVP accessible dans plusieurs villes, selon la couverture des données disponibles. Le cadrage ajoute la mémoire de conversation, la prise en compte de la ville de l’utilisateur, la recherche Web de secours et le suivi du service.

## Fonctionnalités prévues

### Must-Have

- Rechercher des événements à partir d’une ville, d’une période et d’un thème.
- Étendre l’ingestion et l’indexation à plusieurs villes.
- Permettre la saisie manuelle d’une ville ou l’utilisation de la position avec l’accord de l’utilisateur.
- Conserver le contexte de la conversation en cours dans PostgreSQL.
- Compléter les résultats par une recherche Web lorsque le catalogue interne ne suffit pas.
- Suivre la disponibilité, les erreurs, les temps de réponse et l’usage des services externes.
- Concevoir une architecture cloud sécurisée et évolutive.

### Nice-to-Have

- Retrouver les préférences d’un utilisateur entre plusieurs sessions, avec son accord et un mécanisme d’authentification.

## Architecture cible

L’API et l’ingestion sont séparées pour pouvoir les déployer et les faire évoluer indépendamment. Cloud SQL héberge PostgreSQL et l’extension pgvector. Cloud Scheduler lance les tâches d’ingestion exécutées par Cloud Run Jobs.

~~~mermaid
flowchart TB
    User[Utilisateur] --> API[API conteneurisée<br/>Cloud Run]
    API --> DB[(Cloud SQL<br/>PostgreSQL + pgvector)]
    API --> Mistral[API Mistral]
    API -. Recherche complémentaire .-> Brave[Brave Search API]

    Scheduler[Cloud Scheduler] --> Job[Cloud Run Job<br/>Ingestion]
    Job --> Agenda[OpenAgenda]
    Job --> DB

    GitHub[Code source GitHub] --> Registry[Artifact Registry]
    Registry --> API
    Registry --> Job

    Secrets[Secret Manager] --> API
    Secrets --> Job
    API --> Monitoring[Cloud Logging<br/>et Cloud Monitoring]
    Job --> Monitoring
~~~

### Parcours d’une demande

~~~mermaid
flowchart TD
    Q[Question de l’utilisateur] --> Search[Recherche dans PostgreSQL et pgvector]
    Search --> Check{Résultats internes suffisants ?}
    Check -- Oui --> LLM[Formulation avec Mistral]
    Check -- Non --> Web[Recherche Brave Search]
    Web --> Verify[Vérification des dates, lieux et sources]
    Verify --> LLM
    LLM --> Answer[Réponse avec les informations et liens disponibles]
~~~

La réponse doit signaler clairement l’absence de résultat exploitable et ne pas inventer les informations manquantes.

## Planning prévisionnel

Le plan de référence couvre **12 semaines**, organisées en **six sprints de deux semaines**.

| Sprint | Période | Travaux et livrables principaux |
|---|---|---|
| 1 | Semaines 1–2 | Cadrage, besoins, critères d’acceptation et backlog priorisé |
| 2 | Semaines 3–4 | Comparaison des fournisseurs, architecture cible, données et sécurité |
| 3 | Semaines 5–6 | Version alpha : recherche multi-ville et mémoire de la conversation en cours |
| 4 | Semaines 7–8 | Recherche Web, affichage des sources et solution de repli |
| 5 | Semaines 9–10 | Monitoring, tests de qualité, sécurité et charge |
| 6 | Semaines 11–12 | Corrections, documentation, tests d’acceptation et préparation du déploiement |

## Livrables du projet

- Synthèse des besoins, profils utilisateurs et cas d’usage.
- User stories, critères d’acceptation et backlog priorisé.
- Schéma logique et schéma de l’architecture cloud cible.
- Comparaison d’AWS, Microsoft Azure et Google Cloud.
- Justification du choix de Google Cloud.
- Stratégies de déploiement, de modularité et de monitoring.
- Estimations du coût de développement et de l’OPEX.
- Pistes d’optimisation budgétaire et risques associés.

## Estimation du développement initial

Le chiffrage repose sur un **TJM de 400 € HT** pour le Data Engineer. Les contributions des équipes marketing et technique sont internes et ne sont pas facturées séparément.

| Périmètre | Effort estimé | Coût estimé |
|---|---:|---:|
| Fonctionnalités Must-Have | 56 jours-personne | 22 400 € HT |
| Fonctionnalités Nice-to-Have | 10 jours-personne | 4 000 € HT |
| **Total si toutes les fonctionnalités sont réalisées** | **66 jours-personne** | **26 400 € HT** |

~~~mermaid
pie showData
    title Répartition du coût de développement estimé (HT)
    "Must-Have — 22 400 €" : 22400
    "Nice-to-Have — 4 000 €" : 4000
~~~

Le planning de 12 semaines couvre le périmètre Must-Have. Les 10 jours-personne Nice-to-Have sont à reporter ou à intégrer selon la capacité disponible.

## Estimation mensuelle de l’OPEX

Le scénario de référence prévoit **10 000 requêtes API par mois**, **30 tâches d’ingestion mensuelles de 10 minutes** et une base Cloud SQL PostgreSQL configurée en haute disponibilité.

| Poste | Hypothèse de calcul | Estimation mensuelle |
|---|---|---:|
| Google Cloud | Cloud Run, Cloud Run Jobs, Cloud SQL et services associés | 338,91 $ |
| Mistral Large 4 | 2 400 tokens en entrée et 600 en sortie par requête | 29,40 $ |
| Brave Search API | Recherche Web pour environ 20 % des requêtes | 5,00 $ |
| **Total estimé** | Infrastructure et API externes | **373,31 $ / mois** |
| **Projection annuelle** | Total mensuel × 12 | **4 479,75 $ / an** |

~~~mermaid
pie showData
    title OPEX mensuel estimé (USD)
    "Google Cloud — 338,91 $" : 338.91
    "Mistral Large 4 — 29,40 $" : 29.40
    "Brave Search API — 5,00 $" : 5.00
~~~

Les montants des fournisseurs cloud relevés dans les calculateurs sont :

| Fournisseur | Estimation mensuelle de l’infrastructure |
|---|---:|
| AWS | 382,27 $ |
| Microsoft Azure | 422,10 $ |
| **Google Cloud** | **338,91 $** |

Cette comparaison reste indicative, car les paramètres détaillés ne sont pas strictement identiques entre les trois calculateurs. Google Cloud a été retenu pour la cohérence des services managés et la simplicité d’intégration de l’API, des tâches planifiées et de PostgreSQL, et pas uniquement en raison du prix.

Les estimations sont exprimées en dollars américains et doivent être recalculées avec les tarifs et les volumes réellement observés avant un déploiement.

## Optimisations budgétaires étudiées

- Reporter les fonctionnalités Nice-to-Have pour réduire le coût initial de **4 000 € HT**.
- Étudier la mise à zéro de Cloud Run en période de faible activité, en tenant compte du délai au premier appel.
- Garder la haute disponibilité de Cloud SQL en production et réduire les ressources des environnements de test.
- Ajuster le volume et la durée de conservation des journaux.
- Vérifier le besoin du NAT Gateway et de l’équilibreur de charge inclus dans l’estimation.
- Limiter les appels à Mistral Large et déclencher Brave Search lorsque le catalogue interne ne suffit pas.
- Commencer au paiement à l’usage, puis réévaluer les engagements tarifaires après observation de la charge.

## Décisions techniques principales

- Réutiliser le POC RAG pour concentrer le développement sur les évolutions du MVP.
- Séparer l’API utilisateur des traitements d’ingestion.
- Utiliser PostgreSQL avec pgvector pour centraliser les conversations et les données vectorielles.
- Stocker les secrets dans Secret Manager et appliquer des droits IAM limités aux comptes de service.
- Suivre les temps de réponse, les erreurs, les échecs d’ingestion et l’usage des API externes.
- Ne pas considérer les estimations de coût comme des engagements tarifaires.

## Suite technique envisagée

1. Stabiliser le contrat de données des événements et l’ingestion multi-ville.
2. Conteneuriser l’API et le traitement d’ingestion.
3. Déployer un environnement de test sur Google Cloud.
4. Mettre en place PostgreSQL, pgvector et la mémoire de conversation.
5. Intégrer la recherche Web de secours et la traçabilité des sources.
6. Configurer les alertes, sauvegardes et tests de charge avant l’ouverture du service.

## Compétences mobilisées

Architecture cloud, conteneurisation Docker, pipelines d’ingestion, PostgreSQL et pgvector, RAG, intégration d’API, sécurité IAM et gestion des secrets, observabilité, FinOps, priorisation MoSCoW, estimation de charge et planification Agile.

