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

- Rechercher des événements à partir d’une ville, d’une période et d’un thème (US01, 4 j).
- Permettre la saisie manuelle d’une ville ou l’utilisation de la position avec l’accord de l’utilisateur (US02, 4 j).
- Étendre l’ingestion et l’indexation à plusieurs villes (US03, 12 j).
- Conserver le contexte de la conversation en cours dans PostgreSQL et supprimer les échanges à l’expiration de la session (US04, 5 j).
- Compléter les résultats par une recherche Web lorsque le catalogue interne ne suffit pas (US05, 7 j).
- Suivre la disponibilité, les erreurs, les temps de réponse et l’usage des services externes (US06, 6 j).
- Permettre à l’utilisateur de donner son avis sur une réponse (US07, 3 j).
- Concevoir une architecture cloud sécurisée et évolutive (CT01, 15 j).

### Nice-to-Have

- Avec son accord, permettre à l’utilisateur authentifié de conserver son historique entre les sessions, de le consulter, de le désactiver ou de le supprimer (US08, 10 j).

## Architecture cible

L’API et l’ingestion sont séparées pour pouvoir les déployer et les faire évoluer indépendamment. Cloud SQL héberge PostgreSQL et l’extension pgvector en haute disponibilité régionale, avec une instance de secours dans une autre zone. Cloud Scheduler déclenche chaque jour l’ingestion avec Cloud Run Jobs.

~~~mermaid
flowchart TB
    User[Utilisateur] --> API[API conteneurisée<br/>Cloud Run]
    API --> DB[(Cloud SQL<br/>PostgreSQL + pgvector)]
    API -->|Question| Embed[Mistral Embed]
    API --> Mistral[Mistral Large 4]
    API -. Recherche complémentaire .-> Brave[Brave Search API]

    Scheduler[Cloud Scheduler] --> Job[Cloud Run Jobs<br/>Ingestion quotidienne]
    Agenda[OpenAgenda] --> Job
    Job -->|Fiches nouvelles ou modifiées| Embed
    Job -->|Fiches et vecteurs| DB

    GitHub[Code source GitHub] --> Registry[Artifact Registry]
    Registry --> API
    Registry --> Job

    Secrets[Secret Manager] --> API
    Secrets --> Job
    API --> Monitoring[Cloud Logging<br/>et Cloud Monitoring]
    Job --> Monitoring
~~~

Le POC utilise un index FAISS local. Pour le MVP, les instances Cloud Run partageront les fiches et les vecteurs dans PostgreSQL. L’ingestion s’appuiera sur l’identifiant unique OpenAgenda (UID) pour éviter les doublons lors des mises à jour (`UPSERT`). Elle recalculera les vecteurs des fiches nouvelles ou modifiées et désactivera les événements annulés.

Les **5 409 fiches du POC** ont produit 8 286 fragments, soit environ **1,53 vecteur par fiche**. Pour les **54 500 fiches** envisagées, cela représente environ **83 500 vecteurs**. Les 545 mises à jour quotidiennes prévues incluent des fiches existantes. La croissance nette dépendra des créations et des suppressions.

### Parcours d’une demande

~~~mermaid
flowchart TD
    Q[Question de l’utilisateur] --> Session[Contrôle de la session et lecture du contexte]
    Session --> Embed[Vectorisation de la question avec Mistral Embed]
    Embed --> Search[Recherche dans pgvector<br/>Fiches actives, ville et période]
    Search --> Check{Résultats internes suffisants ?}
    Check -- Oui --> LLM[Formulation avec Mistral Large 4]
    Check -- Non --> Web[Recherche Brave Search]
    Web --> Verify[Vérification des dates, lieux et sources]
    Verify --> LLM
    LLM --> Answer[Réponse avec les informations et liens disponibles]
    Answer --> History[Enregistrement dans la conversation autorisée]
~~~

L’API vérifie que la session autorise l’accès à la conversation avant chaque lecture et écriture. Si Camille demande « Je cherche un concert samedi à Toulouse », puis « Et à Bordeaux ? », le chatbot conserve le thème et le jour. Seule la ville change.

Si Brave Search est indisponible, le chatbot utilise les résultats internes vérifiés. En l’absence de résultat fiable, il le signale sans inventer d’information.

Mistral Embed (v23.12) produira des vecteurs de 1 024 dimensions pour les questions et les fiches. Les deux méthodes seront testées dans pgvector avec la distance cosinus, à charge identique, sur le même catalogue et avec les mêmes questions, villes et dates.

| Critère | Recherche exacte | Index HNSW à tester |
|---|---|---|
| Méthode | Comparer tous les vecteurs qui respectent les filtres | Parcourir les liens entre vecteurs proches |
| Temps de recherche SQL | Mesurer le délai que 95 % des recherches ne dépassent pas (p95) | Comparer le p95 à charge égale |
| Rappel à cinq (Recall@5) | Retenir les cinq événements les plus proches comme référence | Mesurer la part de ces événements retrouvés parmi les cinq premiers résultats |
| Stockage estimé | Environ 327 Mio de vecteurs | Environ 652 Mio supplémentaires pour l’index, à mesurer après sa construction |

HNSW sera retenu si la recherche est plus rapide, avec un **Recall@5 moyen d’au moins 90 %** et **aucun résultat hors ville ou hors période**. La recette mesurera aussi le temps de réponse complet et le taux d’erreur, délais dépassés inclus. La pertinence sera vérifiée manuellement.

## Planning prévisionnel

Le plan de référence couvre **12 semaines**, organisées en **six sprints de deux semaines**. La capacité théorique du Data Engineer est de 10 jours-personne par sprint.

| Sprint | Période | Travaux et livrables principaux | Charge | Marge |
|---|---|---|---:|---:|
| 1 | Semaines 1–2 | Cadrage, backlog priorisé et début de l’ingestion multiville | 10 j | 0 j |
| 2 | Semaines 3–4 | Comparaison cloud, architecture cible, poursuite de l’ingestion et localisation | 10 j | 0 j |
| 3 | Semaines 5–6 | Version alpha avec localisation, recherche multiville et mémoire de session | 10 j | 0 j |
| 4 | Semaines 7–8 | Recherche Web, affichage des sources et solution de repli | 9 j | 1 j |
| 5 | Semaines 9–10 | Monitoring, avis utilisateurs, tests de qualité, de sécurité et de charge | 9 j | 1 j |
| 6 | Semaines 11–12 | Corrections, documentation, tests d’acceptation et préparation du déploiement | 8 j | 2 j |
| **Total** | **12 semaines** | **Capacité de 60 jours-personne** | **56 j** | **4 j** |

L’alpha mobilise **21 jours-personne** pour la localisation (4 j), la recherche multiville (12 j) et la mémoire de session (5 j). Ces travaux occupent 5, 7 puis 9 jours sur les trois premiers sprints. Le moteur RAG (3 j) et le cloud (6 j) mobilisent les 9 jours restants.

Il n’y a **aucune marge avant la fin de la semaine 6**. Si l’ingestion prend du retard au sprint 2, le responsable produit peut réduire temporairement le nombre de villes pilotes en conservant la recherche multiville.

À chaque revue de sprint, le Data Engineer présente les jours consommés, le reste à faire, le coût final prévu, les risques et les écarts de planning. Le responsable produit fixe les priorités et valide les livrables. Le sponsor arbitre les demandes de budget supplémentaire. Le responsable technique valide l’architecture et autorise la mise en production. Les décisions figurent dans le compte rendu et le backlog.

## Livrables du projet

- Synthèse des besoins, profils utilisateurs et cas d’usage.
- User stories, critères d’acceptation et backlog priorisé.
- Schéma logique, architecture cloud et schéma de la recherche vectorielle.
- Protocole de comparaison de la recherche exacte et de l’index HNSW.
- Comparaison d’AWS, Microsoft Azure et Google Cloud selon trois scénarios de charge.
- Justification du choix de Google Cloud.
- Stratégies de déploiement, de modularité et de monitoring.
- Estimations des coûts de développement, d’exploitation et de maintenance.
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

Les **56 jours-personne** incluent le cadrage, la conception, le développement, les essais, les corrections, la documentation, la recette et la préparation du déploiement. La mise en place du cloud (CT01) représente **15 jours-personne, soit 6 000 € HT**, déjà compris dans les 22 400 € HT.

La mémoire entre les sessions (US08) est reportée après le lancement. Son intégration porterait la charge à 66 jours-personne, soit 6 jours de plus que la capacité des 12 semaines.

## Estimation mensuelle de l’OPEX

Les estimations du **26 décembre 2026** couvrent **10 000, 100 000 et 1 000 000 de questions par mois**. Les trois scénarios prévoient 30 tâches d’ingestion mensuelles de 10 minutes.

Le pic retenu concentre 1 % des questions du mois sur 10 minutes. Le calcul suppose 5 secondes par réponse, 6 requêtes simultanées et au maximum 5 connexions PostgreSQL par instance Cloud Run. Des tests de charge devront valider ces hypothèses.

| Dimensionnement au pic | 10 000 questions | 100 000 questions | 1 000 000 de questions |
|---|---:|---:|---:|
| Requêtes par seconde au pic | 0,17 | 1,67 | 16,67 |
| Instances Cloud Run | 1 | 2 | 14 |
| Connexions PostgreSQL | 5 | 10 | 70 |

Le calcul prévoit un appel à Mistral Large 4 par question (2 400 tokens en entrée et 600 en sortie) et une recherche Brave pour 20 % des questions, avec 5 $ de crédit mensuel. La vectorisation des questions et des fiches est chiffrée séparément.

| Poste | Hypothèse de calcul | 10 000 questions | 100 000 questions | 1 000 000 de questions |
|---|---|---:|---:|---:|
| Google Cloud | Cloud Run, Cloud Run Jobs, Cloud SQL et services associés | 261,16 $ | 270,86 $ | 286,04 $ |
| Mistral Large 4 | 0,70 $ par million de tokens en entrée et 2,10 $ en sortie | 29,40 $ | 294,00 $ | 2 940,00 $ |
| Brave Search API | 5 $ pour 1 000 recherches | 5,00 $ | 95,00 $ | 995,00 $ |
| Mistral Embed | 40 tokens par question et 300 par fiche actualisée, à 0,10 $ par million de tokens | 0,53 $ | 0,89 $ | 4,49 $ |
| Environnement de test | 40 h par mois sans haute disponibilité, à confirmer par devis | 10,13 $ | 10,13 $ | 10,13 $ |
| **Total technique mensuel** | Infrastructure, API et tests | **306,22 $** | **670,88 $** | **4 235,66 $** |
| **Total technique annuel** | Total mensuel × 12 | **3 674,64 $** | **8 050,56 $** | **50 827,92 $** |
| Charge de maintenance mensuelle | 8 h par jour | 2 jours | 3 jours | 5 jours |
| **Maintenance mensuelle HT** | 400 € HT par jour | **800 €** | **1 200 €** | **2 000 €** |
| **Maintenance annuelle HT** | Coût mensuel × 12 | **9 600 €** | **14 400 €** | **24 000 €** |

~~~mermaid
pie showData
    title Coût technique mensuel pour 10 000 questions (USD)
    "Google Cloud — 261,16 $" : 261.16
    "API Mistral et Brave — 34,93 $" : 34.93
    "Environnement de test — 10,13 $" : 10.13
~~~

Pour 10 000 questions, les **306,22 $** couvrent Google Cloud (261,16 $), les API Mistral et Brave (34,93 $) et les tests (10,13 $). Les sauvegardes, les journaux et la supervision sont déjà inclus dans le devis Google Cloud.

Le Data Engineer prévoit **16, 24 ou 40 heures de maintenance par mois** selon la fréquentation. Ces heures couvrent les corrections, les évolutions, le support, les incidents, le contrôle des ingestions et les tests de restauration. À 10 000 questions, les 16 heures correspondent à **2 jours × 400 € HT = 800 € HT par mois**.

Les projections annuelles supposent une fréquentation constante. Les dollars et les euros HT restent séparés.

La comparaison des **coûts mensuels d’infrastructure** exclut les API externes, les tests et la maintenance. Chaque devis prévoit 1 vCPU et 2 Gio de mémoire pour l’API, ainsi que PostgreSQL en haute disponibilité avec 2 vCPU, 8 Gio de mémoire et 50 Gio de stockage.

| Fournisseur | 10 000 questions | 100 000 questions | 1 000 000 de questions |
|---|---:|---:|---:|
| AWS | 360,51 $ | 361,05 $ | 366,40 $ |
| Microsoft Azure | 319,09 $ | 319,09 $ | 342,09 $ |
| **Google Cloud** | **261,16 $** | **270,86 $** | **286,04 $** |

Pour un million de questions, le coût Azure comprend 341,55 $ du calculateur et 0,54 $ d’ingestion supplémentaire. AWS prévoit une tâche Fargate active en continu. Azure Container Apps et Cloud Run facturent l’API à l’usage. Les quotas gratuits varient selon le fournisseur.

**Google Cloud** présente le coût estimé le plus faible pour les trois scénarios. Cloud Run ajuste le nombre d’instances à la demande et Cloud SQL centralise les événements, les vecteurs et les conversations.

À 10 000 questions, l’infrastructure représente environ 85 % du coût technique. À un million de questions, Mistral Large 4 et Brave Search en représentent environ 93 %.

**Sources consultées le 26 décembre 2026** — [AWS](https://calculator.aws/), [Microsoft Azure](https://azure.microsoft.com/fr-fr/pricing/calculator/), [Google Cloud](https://cloud.google.com/products/calculator?hl=fr), [Mistral AI](https://docs.mistral.ai/fr/inference/pricing), [Brave Search](https://brave.com/fr/search/api/) et [pgvector](https://github.com/pgvector/pgvector).

## Optimisations budgétaires étudiées

- Reporter les fonctionnalités Nice-to-Have pour réduire le coût initial de **4 000 € HT**.
- Étudier la mise à zéro de Cloud Run en période de faible activité, en tenant compte du délai au premier appel.
- Garder la haute disponibilité de Cloud SQL en production et réduire les ressources des environnements de test.
- Ajuster le volume et la durée de conservation des journaux.
- Vectoriser uniquement les fiches nouvelles ou modifiées.
- Limiter la taille du contexte et des réponses de Mistral Large 4.
- Déclencher Brave Search uniquement lorsque le catalogue interne ne suffit pas.
- Automatiser les contrôles d’ingestion et les alertes techniques.
- Commencer au paiement à l’usage, puis réévaluer les engagements tarifaires après observation de la charge.

## Décisions techniques principales

- Réutiliser le POC RAG pour concentrer le développement sur les évolutions du MVP.
- Séparer l’API utilisateur des traitements d’ingestion.
- Utiliser PostgreSQL avec pgvector pour centraliser les conversations et les données vectorielles.
- Stocker les secrets dans Secret Manager et appliquer des droits IAM limités aux comptes de service.
- Suivre les temps de réponse, les erreurs, les échecs d’ingestion et l’usage des API externes.
- Ne pas considérer les estimations de coût comme des engagements tarifaires.

Ces seuils restent à valider. Le suivi nécessite au moins 100 requêtes pour les délais et les erreurs, 1 000 requêtes pour la disponibilité et 30 avis pour la satisfaction.

| Indicateur | Seuil proposé | Responsable | Première action |
|---|---|---|---|
| Temps de réponse complet (p95) | > 5 s sur 15 min | Équipe technique | Localiser le ralentissement |
| Taux d’erreur | > 1 % sur 15 min | Équipe technique | Analyser les journaux |
| Disponibilité | < 99,9 % sur 30 jours | Équipe technique | Vérifier Cloud Run et Cloud SQL |
| Dernier import complet | Plus de 26 h | Data Engineer | Contrôler et relancer l’import |
| Recall@5 moyen | < 90 % par campagne | Data Engineer | Ajuster l’index HNSW |
| Part d’avis positifs | < 85 % sur 30 jours | Équipe produit | Analyser les avis négatifs |
| Budget mensuel consommé | ≥ 80 % | Responsable du projet | Réviser les prévisions |
| Panne complète | Échec du test effectué chaque minute | Équipe technique | Intervenir immédiatement |

## Suite technique envisagée

1. Stabiliser le contrat de données des événements et l’ingestion multi-ville.
2. Conteneuriser l’API et le traitement d’ingestion.
3. Déployer un environnement de test sur Google Cloud.
4. Mettre en place PostgreSQL, pgvector et la mémoire de conversation.
5. Intégrer la recherche Web de secours et la traçabilité des sources.
6. Configurer les alertes, sauvegardes et tests de charge avant l’ouverture du service.

## Compétences mobilisées

Architecture cloud, conteneurisation Docker, pipelines d’ingestion, PostgreSQL et pgvector, RAG, intégration d’API, sécurité IAM et gestion des secrets, observabilité, FinOps, priorisation MoSCoW, estimation de charge et planification Agile.

