# 06 — Mission 1 : audit scientifique du sujet

*Version 1, 29/11/2026. Rédigé par Claude, à discuter avec le chercheur. Rien ici n'est une décision : les options sont reportées dans [05_JOURNAL_DECISIONS.md](05_JOURNAL_DECISIONS.md).*

**Objet audité :** le titre de référence, la problématique, les objectifs et les questions du document maître (sections 4 à 8), ainsi que la fiche de sujet déposée à l'UNCHK (`MSCE-TE.xlsm - MSCE TE.csv`, ligne du chercheur).

**Sources mobilisées :** les documents du projet ([03_TERRAIN_UADB.md](03_TERRAIN_UADB.md)) et trois publications vérifiées le 29/11/2026 (voir [01_BIBLIOGRAPHIE.md](01_BIBLIOGRAPHIE.md), réf. B-001 à B-003). L'état de la littérature n'est **pas** établi ici : c'est l'objet des missions 2 et 5.

---

## Synthèse

| Critère | Appréciation | En bref |
|---|---|---|
| Pertinence | **Forte** | Le besoin est documenté à l'échelle nationale, y compris pour l'UADB (B-001). |
| Précision du titre | **À resserrer** | Le titre est long. Trois termes restent flous : « modèle », « pratiques d'ingénierie pédagogique » et « validation ». |
| Positionnement en Sciences de l'Éducation | **Correct, mais fragile** | Il y a un risque de glisser vers la gouvernance des systèmes d'information ou la conception d'outils. |
| Faisabilité en M2 | **Conditionnelle** | Faisable avec un seul cycle et un périmètre restreint. Non faisable avec une DBR complète et cinq livrables. |
| Questions de recherche | **À reformuler** | La question principale porte sur la démarche (« comment concevoir »), pas sur un objet de connaissance. |

---

## 1. Pertinence du sujet

### 1.1. Pertinence sociale et institutionnelle

FAIT ÉTABLI (B-001, synthèse du rapport ALIVE-UNCHK, 2026, lue par Claude ; le rapport complet de 324 pages n'a pas été lu) :
- L'enquête porte sur 5 037 étudiants et 159 enseignants, dans plusieurs établissements dont l'UADB. Les auteurs décrivent une « absence quasi généralisée de cadres institutionnels d'encadrement ».
- Chez les enseignants, le goulot d'étranglement se situe en aval : 69,2 % ont déjà utilisé l'IA générative, mais seuls 44,7 % en font un usage pédagogique.
- Les enseignants qui l'utilisent pour enseigner s'en servent surtout pour concevoir des ressources pédagogiques (39,4 % d'usage fréquent) et préparer des supports de cours (35,2 %). Ces activités relèvent directement de l'ingénierie pédagogique.
- Parmi les enseignants favorables à un soutien institutionnel, 90,1 % demandent une formation pédagogique, avant le soutien technique (84,2 %).
- Pour l'UADB : 11,1 % des enseignants titulaires sont allés jusqu'à un usage pédagogique effectif, contre 30,4 % à l'UCAD, 37,5 % à l'UGB et 64,3 % à l'UNCHK. Le rapport signale aussi que l'UADB concentre 38,5 % des enseignants permanents qui ne connaissent pas l'IA générative.

INTERPRÉTATION : ces résultats appuient fortement la pertinence du sujet. Le besoin porte précisément sur la transposition pédagogique, et l'UADB fait partie des établissements où l'écart est le plus net.

**Limite à vérifier :** la synthèse ne donne pas l'effectif des enseignants de l'UADB dans l'échantillon. S'il est très faible, le 11,1 % ne peut pas servir d'argument central. Il faut lire le rapport complet avant de citer ce chiffre.

**Conséquence pour le mémoire :** ce rapport, publié par l'établissement même où vous soutenez, doit figurer dans la problématique. Votre mémoire doit s'en distinguer : ALIVE mesure des perceptions et des usages à grande échelle, alors que vous visez les **processus** d'ingénierie pédagogique d'une unité donnée.

### 1.2. Pertinence scientifique

FAIT ÉTABLI (B-002) : Kumar et al. (2024) ont interrogé 15 ingénieurs pédagogiques d'universités du sud-est des États-Unis. Ils observent trois rôles : l'usage de l'IA générative pour leur propre travail, l'accompagnement des enseignants, et la production de formations, de ressources et de lignes directrices. Les participants adoptent une approche prudente.

INFORMATION À CONFIRMER : plusieurs revues systématiques et cadres d'intégration de l'IA générative dans l'enseignement supérieur ont été repérés mais pas lus (voir [01_BIBLIOGRAPHIE.md](01_BIBLIOGRAPHIE.md), section 2).

INTERPRÉTATION : le thème général (IA générative et ingénierie pédagogique, cadres institutionnels d'intégration) **n'est plus nouveau** dans la littérature anglophone. L'originalité ne pourra donc pas reposer sur l'idée d'un « modèle d'intégration ». Trois pistes d'originalité restent à vérifier en mission 2 :
1. Un modèle centré sur les **étapes du processus** de conception et de mise en ligne des cours (section 9.3 du document maître), plutôt que sur la politique institutionnelle ou l'évaluation des étudiants.
2. Le **contexte** : une université publique régionale d'Afrique francophone, avec un service de FOAD aux moyens contraints. B-001 parle de données « quasi inexistantes » en Afrique francophone subsaharienne jusqu'à son enquête.
3. Le **contrôle humain** à chaque étape : savoir ce qui peut être assisté, ce qui doit rester humain, et selon quels critères de qualité.

**Avertissement méthodologique.** L'article qui ressemblait le plus au projet, « EGenAI-DBR: a design-based framework for responsible generative AI integration in higher education » (Saremi et al., 2026), est marqué **RETRACTED** par son éditeur. Il ne doit pas être cité comme appui. Il montre qu'il faut vérifier le statut de chaque article, même lorsqu'il est indexé et publié par un grand éditeur.

### 1.3. Point de vigilance : la solution avant le problème

La fiche de sujet commence ainsi : « proposer une réponse concrète à cette situation ». Le document maître le note lui aussi : il faut d'abord montrer, à partir de données, qu'un modèle est nécessaire **au Pôle FOAD**, et ce qui y manque. Sans diagnostic, le modèle risque d'être un cadre générique transposé à l'UADB.

---

## 2. Précision du titre

> « Conception et validation d'un modèle d'intégration de l'intelligence artificielle générative dans les pratiques d'ingénierie pédagogique universitaire : une recherche-développement menée au sein du Pôle FOAD de l'Université Alioune Diop. »

| Élément | Problème | Question à trancher |
|---|---|---|
| « un modèle d'intégration » | La nature du modèle n'est pas précisée : modèle conceptuel, modèle de processus, cadre de référence ou grille de maturité ? La fiche de sujet ajoute cinq livrables. | Quel est l'objet unique produit par le mémoire ? |
| « pratiques d'ingénierie pédagogique universitaire » | Les pratiques de qui ? À l'UADB, on ne sait pas encore qui conçoit les cours (enseignants seuls, personnel du Pôle FOAD, binôme). Le terme « universitaire » suggère aussi une portée plus large qu'un seul terrain. | Quelle est l'unité d'analyse : l'enseignant, le service, ou la chaîne de production d'un cours ? |
| « validation » | Le terme est fort. En M2, on obtient en général une validation par des experts et une évaluation en contexte pilote, pas une validité établie. | « Validation », « validation par experts » ou « évaluation » ? |
| « recherche-développement » | Le titre dit « recherche-développement », la fiche dit « Design-Based Research ». Ces deux traditions sont proches mais ne se confondent pas, et la DBR suppose en principe plusieurs cycles itératifs. | Quelle tradition méthodologique retenir ? (mission 4) |
| « Université Alioune Diop » | Le nom officiel complet comporte « de Bambey ». | Correction formelle. |
| « Pôle FOAD » | Les archives et la plateforme emploient aussi « IFOAD ». | Quelle est la dénomination officielle ? (document de création à collecter) |

### Reformulations possibles (pistes de discussion, pas des recommandations définitives)

| Option | Proposition | Ce qu'elle change | Ce qu'elle coûte |
|---|---|---|---|
| A — resserrer | « Conception et évaluation d'un modèle d'intégration de l'IA générative dans le processus de conception et de mise en ligne des cours : une recherche-développement au Pôle FOAD de l'Université Alioune Diop de Bambey » | L'objet devient un processus observable ; « évaluation » est plus prudent. | Le titre déposé est modifié (accord du directeur nécessaire). |
| B — insister sur le contrôle humain | « Intégrer l'IA générative dans l'ingénierie pédagogique des cours à distance : conception et validation par experts d'un modèle de processus au Pôle FOAD de l'UADB » | La validation annoncée est réaliste ; « FOAD » est explicite. | Pas d'expérimentation en contexte réel : la dimension DBR s'affaiblit. |
| C — diagnostic puis modèle | « Pratiques d'ingénierie pédagogique et IA générative au Pôle FOAD de l'UADB : diagnostic et proposition d'un modèle d'intégration validé par des experts » | Le diagnostic devient une contribution à part entière, ce qui est sûr en M2. | Le volet « développement » est moins ambitieux. |
| D — garder le titre actuel | Titre inchangé | Pas de démarche administrative. | Les flous du tableau ci-dessus doivent être levés dans l'introduction et la méthodologie. |

---

## 3. Positionnement en Sciences de l'Éducation

FAIT ÉTABLI : le sujet relève du parcours Technologies éducatives de la filière Sciences de l'Éducation de l'UNCHK (page de garde).

INTERPRÉTATION, avec deux risques de dérive :
1. **Vers la gouvernance des systèmes d'information.** Parmi les six dimensions du document maître (section 9), plusieurs (gouvernance, environnement technologique, protection des données) relèvent du management ou de l'informatique. Si elles sont traitées à égalité, le mémoire risque de devenir un document de stratégie institutionnelle.
2. **Vers la conception d'outils.** Votre profil technique et l'existence d'appScenarisation peuvent tirer le travail vers un outil logiciel. En Sciences de l'Éducation, l'objet doit rester **éducatif** : les pratiques professionnelles, la qualité pédagogique des dispositifs, les compétences des acteurs.

PROPOSITION MÉTHODOLOGIQUE : faire de la dimension 9.3 (intégration dans les processus d'ingénierie pédagogique) le cœur du modèle. Les cinq autres dimensions seraient traitées comme des **conditions** de cette intégration, et non comme des composantes de même rang. Côté cadre théorique (mission 3), cela donne pour ancrage principal l'ingénierie pédagogique, l'analyse des pratiques professionnelles et la recherche-développement en éducation. Les modèles d'acceptation (TAM, UTAUT), issus de la psychologie et des systèmes d'information, ne seraient mobilisés que pour le critère d'acceptabilité.

---

## 4. Faisabilité en Master 2

| Facteur | Constat | Niveau de risque |
|---|---|---|
| Calendrier | Inconnu. La page de garde indique 2024-2025 ; nous sommes en novembre 2026. | **Bloquant tant que ce n'est pas précisé** |
| Accès au terrain | Excellent : vous êtes en poste au Pôle FOAD et les traces Moodle (184 cours) ainsi que les archives sont accessibles. | Faible, mais une autorisation formelle est nécessaire |
| Biais de position | Vous êtes chef de service, concepteur d'un outil d'IA générative et chercheur. Une relation fonctionnelle existe avec les participants potentiels. | **Élevé** si rien n'est explicitement prévu |
| Recrutement pour un pilote | B-001 suggère un faible usage pédagogique de l'IA générative à l'UADB. Trouver des enseignants volontaires peut être difficile. C'est aussi un résultat de diagnostic. | Moyen |
| DBR complète (plusieurs cycles) | Durée incompatible avec un M2, sauf calendrier long. | **Élevé** |
| Un seul cycle (diagnostic, conception, un pilote limité, évaluation par experts, révision) | Réaliste si le périmètre se limite à quelques cours et à quelques étapes du processus. | Moyen |
| Cinq livrables annoncés dans la fiche | Trop pour un M2. Le modèle et un seul instrument (par exemple la grille ou le protocole de validation) semblent un maximum. | **Élevé** |
| Coût et dépendance technologique | B-001 : le coût est le premier obstacle cité par les enseignants (56,3 %). appScenarisation dépend d'une API commerciale, alors que le document maître (section 9.5) demande de ne pas dépendre d'un seul fournisseur sans justification. | Moyen : à justifier ou à neutraliser |
| Compétences d'analyse | Votre compétence technique est forte. Celle en analyse qualitative (codage, triangulation) est à vérifier. | À évaluer avec vous |

INTERPRÉTATION : le sujet est faisable en M2 **à trois conditions** :
1. Réduire la recherche à un seul cycle, sur un périmètre explicite.
2. Ne viser qu'une seule contribution principale (le modèle) et une procédure de validation proportionnée.
3. Traiter la posture du chercheur comme un élément de méthode, et non comme une simple précaution.

---

## 5. Questions de recherche

**Question principale actuelle :** « Comment concevoir et valider un modèle… ? »

Critique : une question en « comment concevoir » porte sur la démarche du chercheur. Elle a pour réponse la méthodologie elle-même, pas un résultat. Le jury peut objecter que la question se confond avec le plan de travail.

Pistes de reformulation (HYPOTHÈSES de travail, à rediscuter après la mission 2) :
- « Quelles composantes et quelles conditions un modèle d'intégration de l'IA générative dans le processus de conception des cours doit-il comporter pour être jugé pertinent, faisable et acceptable par les acteurs du Pôle FOAD de l'UADB ? »
- Ou, en deux temps : « Comment l'IA générative est-elle actuellement mobilisée dans les pratiques d'ingénierie pédagogique du Pôle FOAD ? » (diagnostic), puis « Dans quelle mesure un modèle construit à partir de ce diagnostic est-il jugé pertinent, cohérent et applicable ? » (validation).

Remarque sur les questions secondaires : la QS4 (« Quelles modalités permettent d'expérimenter… ») et la QS5 (« Selon quels critères… valider… ») sont aussi des questions de méthode. Elles relèvent du chapitre méthodologique, pas des questions de recherche.

---

## 6. Ce qu'il faut de vous pour la mission 2

1. **Calendrier** : date de dépôt et date de soutenance prévues ? L'année 2024-2025 de la page de garde est-elle à jour ?
2. **Statut du titre** : le titre et la fiche de sujet ont-ils été validés par l'UNCHK ou par le Pr GUEYE ? Peuvent-ils encore changer ?
3. **Qui fait l'ingénierie pédagogique au Pôle FOAD ?** Combien de personnes, avec quels rôles ? Les enseignants conçoivent-ils seuls leurs cours, avec le Pôle, ou le Pôle les met-il seulement en ligne ?
4. **Exigences de l'UNCHK** pour le mémoire de M2 : volume attendu, terrain obligatoire, guide de rédaction, style bibliographique.
5. **appScenarisation** : souhaitez-vous qu'il fasse partie de la recherche (cas étudié, artefact expérimenté) ou qu'il en reste en dehors ?
