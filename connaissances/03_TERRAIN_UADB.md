# 03 — Terrain : UADB, CRI, Pôle FOAD

*Créé le 29/11/2026 à partir des fichiers du dossier `C:\WEBDEV\.PLAN_LOGIQUE_METIER_POLE_FOAD` (lecture seule ; aucun secret ni donnée personnelle recopié). Espace E du document maître, mission 6.*

**Nature des informations.** Sauf mention contraire, les faits ci-dessous viennent de **documents de travail internes** produits par le chercheur dans le cadre de ses fonctions (relevés techniques, cahiers des charges, rapports d'outils). Ce sont des faits documentés à une date donnée, pas des sources institutionnelles officielles. Pour le mémoire, chaque chiffre devra être confirmé par une source citable (document officiel, autorisation d'usage, relevé daté et reproductible).

---

## 1. Cadre académique du mémoire

| Élément | Information | Source | Statut |
|---|---|---|---|
| Établissement de diplomation | UNCHK (Université Numérique Cheikh Hamidou Kane), Pôle Lettres, Sciences Humaines et de l'Éducation (LSHE) | Page de garde `MEMOIRE_OMAR_KASSE_M2_SE_TE_LSHE.docx` | FAIT DOCUMENTÉ |
| Filière / parcours | Sciences de l'Éducation / Technologies éducatives | Page de garde | FAIT DOCUMENTÉ |
| Direction | Pr Amadou Dahirou GUEYE (vice-recteur chargé des études à l'UAM, selon la fiche de sujet) | Page de garde ; fiche `MSCE-TE.xlsm - MSCE TE.csv` | FAIT DOCUMENTÉ |
| Supervision | Serigne Ababacar Cissé BA | Page de garde | FAIT DOCUMENTÉ |
| Année académique | 2024-2025 sur la page de garde | Page de garde | INFORMATION À CONFIRMER : le document maître est daté du 29/11/2026 |
| Terrain | Pôle FOAD du CRI, Université Alioune Diop de Bambey (UADB) | Document maître | FAIT DOCUMENTÉ |

**Incohérences à trancher avec le chercheur :**
1. Le document maître indique « Institution de recherche : UADB ». D'après la page de garde, le mémoire est soutenu à l'**UNCHK** ; l'UADB est le **terrain**. À reformuler (décision en attente DA-04).
2. Le document maître écrit « Université Numérique Cheikh Amadou Kane ». FAIT ÉTABLI : le nom officiel est **Université numérique Cheikh Hamidou Kane** (UN-CHK), créée en 2013, anciennement Université virtuelle du Sénégal (source : rapport ALIVE, B-001). À corriger dans le document maître.
3. La fiche de sujet déposée annonce déjà la DBR et cinq livrables (modèle validé, référentiel de compétences, guide méthodologique, charte d'usage responsable, outil d'évaluation de la maturité). Le document maître les traite comme des résultats *potentiels*. Voir [02_METHODOLOGIE.md](02_METHODOLOGIE.md).

## 2. L'UADB

| Élément | Information | Source | Statut |
|---|---|---|---|
| Composantes présentées sur le site officiel | UFR SATIC, UFR SDD, UFR ECOMIJ, ISFAR, Centre de ressources de Dakar | Cahier des charges du portail (`.FromMoodletoMoodle1/Portail_FOAD_UADB/Cahier_des_charges_et_prompt_maitre_Portail_FOAD_UADB.md`), qui renvoie au site officiel | À VÉRIFIER sur le site officiel |
| Effectifs et offre | 9 859 étudiants, 32 licences, 46 masters en 2024-2025 | Même cahier des charges, qui précise « à faire confirmer par le CRI avant publication » | INFORMATION À CONFIRMER : ne pas citer sans source officielle |
| Offre de formation | Référentiel SIDEL : 113 formations, 142 maquettes, environ 2 000 matières extraites | `_dashboard-etude/01_cartographie.md` (C3) ; `S1_registre_classes/RAPPORT_CROISEMENT.md` (18/11/2026) | FAIT DOCUMENTÉ (relevé interne) |
| Fiches de diplômes | Rangées par composante (ECOMIJ, ISFAR, SATIC, SDD) | `SIDEL/Fiches_diplomes_UAD/` | FAIT DOCUMENTÉ |
| IA générative chez les enseignants de l'UADB | Taux de conversion jusqu'à l'usage pédagogique : 11,1 % chez les titulaires (UCAD 30,4 %, UGB 37,5 %, UNCHK 64,3 %) ; l'UADB concentre 38,5 % des permanents qui ne connaissent pas l'IA générative | Rapport ALIVE-UNCHK 2026, synthèse (B-001) | FAIT ÉTABLI (source publiée), mais **effectif UADB inconnu** : vérifier dans le rapport complet avant usage |

## 3. Le Pôle FOAD du CRI

### 3.1. Mission et rattachement

| Élément | Information | Source | Statut |
|---|---|---|---|
| Rattachement | Pôle FOAD du Centre des Ressources Informatiques (CRI) | Cahier des charges du portail | FAIT DOCUMENTÉ (document interne) |
| Fonction du chercheur | Chef du service pédagogique chargé de la mise en ligne des cours | Document maître | FAIT DOCUMENTÉ |
| Texte de création, organigramme, missions officielles, effectifs du personnel | — | — | **À COLLECTER** (section 5) |

### 3.2. Environnement technologique (relevés de novembre 2026)

| Élément | Information | Source | Statut |
|---|---|---|---|
| Plateforme de cours | Moodle 5.0.11 sur `ifoad.uadb.edu.sn/mutualisation`, en production depuis le 11/11/2026 après migration depuis Moodle 4.1 | `taf.md` (13/11) ; `_dashboard-etude/01_cartographie.md` (20/11) | FAIT DOCUMENTÉ |
| Cours | 184 cours ; 167 au format « thématique » | Même source ; `appScenarisation/docs/BRIEF.md` | FAIT DOCUMENTÉ |
| Comptes | Environ 4 565 comptes reliés au portail, 4 comptes manuels (11/11/2026) | `taf.md` | FAIT DOCUMENTÉ |
| Portail | Joomla 6.2.0, connexion unique vers Moodle (Joomdle) | Cartographie | FAIT DOCUMENTÉ |
| Classes virtuelles | Règle : Zoom pour l'ISFAR, Google Meet pour les autres composantes ; programmation automatisée à partir des plannings reçus par courriel | `taf.md` ; `RAPPORT_CROISEMENT.md` | FAIT DOCUMENTÉ |
| Sécurité | Intrusion sur le portail le 16/11/2026, nettoyage et confinement | Cartographie | FAIT DOCUMENTÉ. Utile pour la dimension « environnement technologique » et « sécurité des données » du modèle |

### 3.3. Pratiques pédagogiques visibles dans la plateforme

Ces chiffres viennent de la copie locale de Moodle du 05/11/2026 (`appScenarisation/docs/BRIEF.md`). Ce sont des **traces d'usage**, pas des pratiques observées. Les exploiter dans le mémoire suppose une autorisation et une extraction documentée (voir [04_DONNEES_RECHERCHE.md](04_DONNEES_RECHERCHE.md)).

| Indicateur | Valeur relevée |
|---|---|
| Activités les plus présentes | étiquettes 938, fichiers 509, quiz 455, forums 230, pages 179, livres 92, dossiers 81, devoirs 51, présences 48 |
| Vues sur 12 mois | fichiers 55 562, glossaires 44 790, devoirs 40 202, forums 26 443, quiz 13 973, pages 11 637 |
| Suivi d'achèvement activé | 36 cours sur 184 |

HYPOTHÈSE à vérifier : la prédominance des fichiers déposés et des étiquettes suggère des cours surtout transmissifs ; seule une analyse des cours et des entretiens permettrait de l'affirmer.

### 3.4. Usages existants de l'IA générative au Pôle FOAD

| Élément | Information | Source | Statut |
|---|---|---|---|
| appScenarisation | Outil en ligne de commande : à partir d'un syllabus, retrouve le cours Moodle et demande à un modèle d'IA générative (Claude, API Anthropic) un plan de séquences limité à un catalogue d'activités ; produit une « revue » à relire. N'écrit rien dans Moodle. | `.FromMoodletoMoodle1/appScenarisation/README.md`, `docs/BRIEF.md`, `docs/BRIEF_2.md` | FAIT DOCUMENTÉ |
| État | Version 1 (09/11/2026), en pause ; essayée sur 4 syllabus réels et des syllabus de substitution | Cartographie ; `BRIEF_2.md` | FAIT DOCUMENTÉ |
| Principes de conception déjà présents | Contrôle humain (revue avant toute action), catalogue fermé d'activités, alignement objectifs → évaluation → activités, refus d'inventer les données absentes, protection des coordonnées des enseignants | `BRIEF.md` | FAIT DOCUMENTÉ |
| Autres usages | Plusieurs outils d'exploitation du dossier ont été conçus avec un agent d'IA (cf. consignes de `PromptsAPP_Interface_FOAD.md`) | Dossier parent | FAIT DOCUMENTÉ |
| Usages par les enseignants et le reste du personnel | — | — | **INCONNU** : c'est l'objet du diagnostic (QS1) |

**Portée pour le mémoire (à discuter, rien n'est décidé) :**
- L'existence d'appScenarisation contredit en partie l'idée d'un terrain « sans intégration ». Il s'agit toutefois d'un usage porté par le chercheur lui-même, pas d'une intégration institutionnelle.
- Elle pose une question de posture : le chercheur est à la fois praticien, concepteur d'un outil d'IA et évaluateur du modèle. À expliciter (voir [02_METHODOLOGIE.md](02_METHODOLOGIE.md), section 7).
- PROPOSITION MÉTHODOLOGIQUE : l'outil pourrait servir de cas documenté pour la phase de diagnostic ou d'artefact pour l'expérimentation. Décision en attente DA-07.

### 3.5. Corpus documentaire historique

`ARCHIVES/FOAD` contient des documents 2018-2021 qui renseignent sur l'histoire des pratiques d'ingénierie pédagogique :

| Dossier | Contenu repéré (titres de fichiers seulement, non lus) | Intérêt possible |
|---|---|---|
| `1 ifoad 2019-2020/AUF/Formation Hybride/` | Programme de formation des enseignants au cours hybride (AUF), fiche de scénarisation, grille d'analyse de formation, supports sur les objectifs pédagogiques et l'évaluation | Pratiques et outils d'ingénierie pédagogique déjà diffusés |
| `1 ifoad 2019-2020/Remediation Covid 19/` | Situation des cours, perspectives, listes enseignants-cours | Réponse du Pôle à la crise, état de la mise en ligne |
| `1 ifoad 2019-2020/Cours MRO/` | Fiche de présentation et de scénarisation d'un cours mutualisé | Gabarit de scénarisation utilisé |
| `2 ifoad 2018-2019/Réunion/` | Compte rendu de réunion (oct. 2018), rapports de connexion | Gouvernance, suivi |
| Tableaux de bord IFOAD 2018-2019 à 2020-2021 | Fichiers Excel | Indicateurs historiques |

Attention : plusieurs sous-dossiers contiennent des listes nominatives d'étudiants, des états de connexion individuels et des fiches de vacation. Ils ne sont pas utilisables comme données de recherche sans autorisation et anonymisation.

## 4. Acteurs potentiels de l'étude

À compléter avec le chercheur. Ne pas présumer leur disponibilité ni leurs usages.

| Catégorie | Ce que l'on sait | À établir |
|---|---|---|
| Enseignants des 4 composantes | Ils produisent les syllabus et les contenus ; les cours sont rattachés aux maquettes SIDEL | Effectifs, statut (permanents, vacataires), usages de l'IA |
| Personnel du Pôle FOAD | Le chercheur dirige le service pédagogique de mise en ligne | Composition du Pôle, rôles (ingénieurs pédagogiques, techniciens), effectifs |
| Responsables CRI et UFR | — | Interlocuteurs pour les autorisations et la gouvernance |
| Tuteurs | Mentionnés dans le cahier des charges du portail | Existence et rôle effectifs à l'UADB |
| Étudiants | Utilisateurs finaux des cours | Inclus ou non dans l'étude ? (périmètre) |

## 5. Documents institutionnels à collecter

| Document | Pourquoi | Statut |
|---|---|---|
| Texte de création et organigramme du CRI et du Pôle FOAD | Mission officielle, rattachement | À COLLECTER |
| Fiche de poste du chercheur | Posture, rapports fonctionnels | À COLLECTER |
| Plan stratégique de l'UADB ; politique ou schéma directeur du numérique | Dimension gouvernance | À COLLECTER |
| Textes sur la FOAD et la mutualisation des cours à l'UADB | Cadre des pratiques | À COLLECTER |
| Charte informatique, règles d'usage, éventuelle note sur l'IA | Dimension éthique et gouvernance | À COLLECTER (vérifier si un texte sur l'IA existe) |
| Procédure ou gabarit de mise en ligne d'un cours | Processus d'ingénierie actuel | À COLLECTER (comparer avec les fiches de scénarisation des archives) |
| Statistiques officielles (effectifs, formations) | Remplacer les chiffres non confirmés de la section 2 | À COLLECTER auprès du CRI ou de la scolarité |
| Autorisation de recherche sur le terrain | Éthique | À DEMANDER |
| Texte de loi sénégalais sur les données personnelles | Cadre juridique | À COLLECTER (texte officiel) |
