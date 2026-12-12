# Tutoriels et parcours de maîtrise

Les tutoriels couvrent l’utilisation du framework et l’extension de son moteur.
Choisissez un niveau et un objectif, puis suivez les étapes, leurs vérifications
et les exercices. Chaque atelier précise ses besoins en données, checkpoints,
compilation et matériel. Les ateliers d’extension commencent par un exemple
utilisable, puis distinguent le travail intermédiaire, avancé et expert.

## Règle de définition des architectures

Les architectures du registre sont écrites en C/C++ dans une classe dérivée
de `Model`. JavaScript permet aussi de composer un prototype avec `nn.Module`
ou `nn.Sequential`, puis de construire son graphe natif. Lua et JSON
sélectionnent, configurent et exécutent les modèles. MPK transporte
l’architecture sans les poids ; sa prise en charge des graphes reste partielle. Le
[contrat des architectures](Devs-08-Architecture-Contract) s’applique à
tous les parcours.

## Choisir son niveau

| Niveau | Point de départ | Résultat visé |
| --- | --- | --- |
| 1 — Découverte | Vous savez ouvrir un terminal. | Lancer et inspecter un modèle enregistré sans dataset. |
| 2 — Pratique | Vous savez modifier une option. | Préparer des données, entraîner, valider, reprendre et inférer. |
| 3 — Autonomie | Vous savez gérer un checkpoint et lire une loss. | Reproduire et comparer les runs, leurs ressources et leurs métriques. |
| 4 — Développement de modèles | Vous connaissez C++ et les formes de tenseurs. | Ajouter une classe dérivée de `Model` et vérifier ses gradients. |
| 5 — Expertise moteur | Vous savez développer un backward ou un kernel. | Étendre les runtimes et prouver leur conformité numérique. |

Votre niveau peut varier selon le sujet. Les
[parcours détaillés](Getting-Started-06-Learning-Paths) proposent des
critères de passage et des exercices.

## Parcours guidés

### Niveau 1 — Du terminal au checkpoint

1. [Installer et configurer Mímir](Tuto-10-Tuto-Installation-Configuration).
2. [Comprendre le framework en trois étapes](Tuto-01-Cours-Framework-3-Etapes).
3. [Écrire un script Lua et entraîner sur des données synthétiques](Tuto-03-Tuto-Coder-Script).
4. [Passer du registre au checkpoint sans dataset](Tuto-08-Tuto-Registre-Pipeline-Checkpoint).

Vous avez terminé lorsque vous distinguez architecture C++, configuration,
script de run et poids sauvegardés. Le script de l’atelier 03 rend une mise
à jour observable sans dataset ; l’atelier 10 transforme ses choix en fichier
de configuration réutilisable.

### Prototyper directement en JavaScript

Le [tutoriel 18 — Architecture JavaScript](Tuto-18-Tuto-Architecture-JavaScript)
montre comment composer des couches dans un script, écrire un `forward`,
calculer les gradients natifs et exporter un MPK source ou binaire. Les poids
sont sauvegardés séparément, puis rechargés avec l’architecture.
La [référence JS](API-Reference-21-JavaScript-API) décrit les couches,
les formes fixes et les limites de cette API FLOAT32.

### Niveau 2 — Un apprentissage observable

1. [Préparer les données et le tokenizer](Tuto-11-Tuto-Donnees-Tokenizer).
2. [Entraîner, valider, reprendre et inférer](Tuto-12-Tuto-Entrainement-Validation-Reprise-Inference).
3. [Observer et diagnostiquer un run](Tuto-14-Tuto-Viz-Metriques-Diagnostic).
4. [Choisir une famille de modèles](Tuto-13-Tuto-Familles-De-Modeles).
5. Essayer un [optimiseur existant](Tuto-19-Tuto-Ajouter-Optimiseur) et comparer
   les [losses de reconstruction](Tuto-20-Tuto-Ajouter-Loss-Reconstruction),
   en suivant seulement leurs premiers niveaux.

Vous avez terminé lorsque vous retrouvez les entrées, le tokenizer, les
métriques train/validation et le checkpoint d’un même run.

### Niveau 3 — Reproduire et comparer

1. [Rejouer le cycle d’apprentissage](Tuto-12-Tuto-Entrainement-Validation-Reprise-Inference)
   avec un seul changement de configuration.
2. [Mesurer mémoire, performances et routage](Tuto-15-Tuto-Memoire-Performances-Runtimes).
3. [Étudier les profils de compilation, AMP et DDP](Tuto-16-Tuto-Compilation-Portabilite-AMP-DDP).
4. [Générer un rapport et lire ses preuves](Tuto-22-Tuto-Generer-Lire-Rapports).
5. [Configurer le suivi HTOP/Viz](Tuto-21-Tuto-Modifier-HTOP-Viz).
6. [Automatiser scripts, exports et vérifications](Tuto-17-Tuto-Scripting-Exports-Tests-Contribution).

Vous avez terminé lorsque vous distinguez backend compilé, initialisé, annoncé
comme natif et réellement utilisé par une opération.

### Niveau 4 — Ajouter une architecture native

1. Lire le [contrat de définition](Devs-08-Architecture-Contract).
2. [Ajouter une classe dérivée de Model](Tuto-02-Tuto-Ajouter-Modele).
3. Étudier [couches, formes et connexions](Devs-02-Building-Models-And-Layers).
4. [Suivre le contrat d’une opération et de son backward](Tuto-05-Tuto-Ajouter-Op).
5. [Valider un VAEConv et son prior sans dataset](Tuto-07-Tuto-VAEConv-Sans-Dataset).
6. Ajouter une [loss de reconstruction](Tuto-20-Tuto-Ajouter-Loss-Reconstruction)
   ou un [optimiseur](Tuto-19-Tuto-Ajouter-Optimiseur) avec son oracle numérique.

Vous avez terminé lorsque votre classe est créée par le registre, que les
gradients atteignent ses paramètres et qu’un checkpoint recharge ses résultats.

### Niveau 5 — Étendre le moteur

1. [Modifier ou ajouter un runtime](Tuto-04-Tuto-Modifier-Ou-Ajouter-Runtime).
2. [Implémenter et tester une opération](Tuto-05-Tuto-Ajouter-Op).
3. [Mesurer planner, mémoire et kernels](Tuto-15-Tuto-Memoire-Performances-Runtimes).
4. [Vérifier les configurations matérielles et distribuées](Tuto-16-Tuto-Compilation-Portabilite-AMP-DDP).
5. [Modifier une métrique ou une commande HTOP/Viz](Tuto-21-Tuto-Modifier-HTOP-Viz).
6. [Étendre un bridge ou en ajouter un](Tuto-23-Tuto-Etendre-Ajouter-Bridge).
7. [Préparer les tests et la contribution](Tuto-17-Tuto-Scripting-Exports-Tests-Contribution).

Un résultat CPU ne valide pas un GPU. Une compilation AMP/DDP ne prouve pas que
le run les utilise. Les tutoriels séparent les preuves propres à chaque
environnement.

## Couverture des demandes et progression

Chaque ligne mène à un résultat concret. Vous pouvez lire le premier niveau
sans réaliser immédiatement l’extension avancée. Les types et algorithmes
pédagogiques à ajouter sont signalés dans leur atelier ; ils ne sont pas des
fonctionnalités déjà disponibles.

| Sujet et atelier | Débutant | Intermédiaire | Avancé / expert |
| --- | --- | --- | --- |
| [Utiliser Mímir — 08](Tuto-08-Tuto-Registre-Pipeline-Checkpoint) | Créer et inspecter un modèle | Allouer, exécuter et sauvegarder | Expliquer les artefacts et vérifier la reprise |
| [Écrire un script — 03](Tuto-03-Tuto-Coder-Script) | Exécuter un petit entraînement synthétique | Lire les arguments et contrôler les gradients | Orchestrer reprise, métriques et erreurs |
| [Écrire une configuration — 10](Tuto-10-Tuto-Installation-Configuration) | Lancer avec les valeurs choisies | Déplacer les options dans JSON | Vérifier priorités, environnement et reproductibilité |
| [Créer un modèle depuis une classe — 02](Tuto-02-Tuto-Ajouter-Modele) | Lire la configuration d’une classe enregistrée | Construire la topologie C++ | Enregistrer, entraîner et recharger la classe |
| [Écrire un runtime — 04](Tuto-04-Tuto-Modifier-Ou-Ajouter-Runtime) | Suivre Add et ses gradients | Exécuter un runtime CPU par le routeur | Intégrer la famille et prouver le port matériel |
| [Ajouter une opération — 05](Tuto-05-Tuto-Ajouter-Op) | Calculer sortie et gradient attendus | Implémenter TutorialCube sur CPU | Intégrer autograd, modèle, formats et runtimes |
| [Ajouter un optimiseur — 19](Tuto-19-Tuto-Ajouter-Optimiseur) | Observer SGD sur un petit MLP | Suivre état, scheduler et dispatch | Ajouter SignSGD, checkpoint et refus device |
| [Ajouter une loss de reconstruction — 20](Tuto-20-Tuto-Ajouter-Loss-Reconstruction) | Choisir MSE, MAE ou Huber | Vérifier un gradient natif | Ajouter LogCosh, réduction, sélecteurs et port device |
| [Modifier HTOP/Viz — 21](Tuto-21-Tuto-Modifier-HTOP-Viz) | Configurer le suivi | Publier une métrique commune | Relier réglage, rendu et événements |
| [Générer et lire un rapport — 22](Tuto-22-Tuto-Generer-Lire-Rapports) | Produire HTML, Markdown et texte | Lire courbes, graphe et checkpoint | Vérifier provenance et export pendant le run |
| [Étendre ou ajouter un bridge — 23](Tuto-23-Tuto-Etendre-Ajouter-Bridge) | Exécuter une API disponible | Suivre arguments, résultat et erreur | Relier le contrat natif, les adaptateurs et leurs tests |

## Trouver un atelier par aspect

| Aspect | Atelier | Référence |
| --- | --- | --- |
| Installation, CLI, configuration JSON et `env` | [10 — Installation](Tuto-10-Tuto-Installation-Configuration) | [CLI](Getting-Started-03-CLI) |
| Modèle, registre et cycle de vie | [08 — Registre au checkpoint](Tuto-08-Tuto-Registre-Pipeline-Checkpoint) | [02 — Classe native](Tuto-02-Tuto-Ajouter-Modele) |
| Lua, arguments et scripts | [03 — Script Lua](Tuto-03-Tuto-Coder-Script) | [17 — Automatisation](Tuto-17-Tuto-Scripting-Exports-Tests-Contribution) |
| Composition objet JS, gradients et export MPK | [18 — Architecture JavaScript](Tuto-18-Tuto-Architecture-JavaScript) | [API JavaScript](API-Reference-21-JavaScript-API) |
| Texte, images, audio, vidéo, annotations | [11 — Données](Tuto-11-Tuto-Donnees-Tokenizer) | [Données et formats](User-Guide-03-Data) |
| BPE, vocabulaire et contexte | [11 — Tokenizer](Tuto-11-Tuto-Donnees-Tokenizer) | [Tokenizer et encodeur](User-Guide-07-Tokenizer-Encoder) |
| Loss, gradients, optimiseur et validation | [12 — Apprentissage](Tuto-12-Tuto-Entrainement-Validation-Reprise-Inference) | [Autograd](Architecture-Internals-13-Autograd-Gradients) |
| Optimiseurs, moments, scheduler et reprise | [19 — Ajouter un optimiseur](Tuto-19-Tuto-Ajouter-Optimiseur) | [Checkpoints](User-Guide-08-Checkpoints) |
| Reconstruction, réduction et dérivée de loss | [20 — Ajouter une loss](Tuto-20-Tuto-Ajouter-Loss-Reconstruction) | [Autograd](Architecture-Internals-13-Autograd-Gradients) |
| Reprise, checkpoints et inférence | [12 — Apprentissage](Tuto-12-Tuto-Entrainement-Validation-Reprise-Inference) | [Checkpoints](User-Guide-08-Checkpoints) |
| Causal LM, Transformer, T5 et VAE texte | [13 — Familles](Tuto-13-Tuto-Familles-De-Modeles) | [Guide causal](User-Guide-12-Transformer-GPT) |
| Vision, VAEConv, convolutions 2D/3D/4D | [07 — VAEConv](Tuto-07-Tuto-VAEConv-Sans-Dataset) | [13 — Familles](Tuto-13-Tuto-Familles-De-Modeles) |
| Diffusion, Lumen et conditionnement | [13 — Familles](Tuto-13-Tuto-Familles-De-Modeles) | [Diffusion](User-Guide-13-Diffusion) |
| Viz, Htop, tips et projection 3D | [14 — Observation](Tuto-14-Tuto-Viz-Metriques-Diagnostic) | [Projection 3D](User-Guide-18-Projection-3D) |
| Configuration et extension de HTOP/Viz | [21 — Modifier HTOP/Viz](Tuto-21-Tuto-Modifier-HTOP-Viz) | [14 — Observation](Tuto-14-Tuto-Viz-Metriques-Diagnostic) |
| Rapports HTML, Markdown, texte et provenance | [22 — Générer et lire un rapport](Tuto-22-Tuto-Generer-Lire-Rapports) | [17 — Automatisation](Tuto-17-Tuto-Scripting-Exports-Tests-Contribution) |
| RAM, allocator et scratchpads | [15 — Mémoire](Tuto-15-Tuto-Memoire-Performances-Runtimes) | [Gestion mémoire](User-Guide-09-Memory) |
| Planner, calibration, fusion, benchmarks | [15 — Performances](Tuto-15-Tuto-Memoire-Performances-Runtimes) | [Planner](Architecture-Internals-22-Planning) |
| CPU/SIMD, Vulkan, OpenCL, CUDA et ROCm | [15 — Runtimes](Tuto-15-Tuto-Memoire-Performances-Runtimes) | [16 — Compilation](Tuto-16-Tuto-Compilation-Portabilite-AMP-DDP) |
| AMP, dtypes et DDP/MPI | [16 — AMP et DDP](Tuto-16-Tuto-Compilation-Portabilite-AMP-DDP) | [Variables d’environnement](API-Reference-22-Environment-Variables) |
| Layers et parité numérique | [05 — Opération](Tuto-05-Tuto-Ajouter-Op) | [Contrats des ops](Architecture-Internals-14-Layers-And-Ops) |
| Nouveaux backends et dispatcher | [04 — Runtime](Tuto-04-Tuto-Modifier-Ou-Ajouter-Runtime) | [Développement runtime](Devs-04-Runtime-Development) |
| SafeTensors, RawFolder, DebugJSON et bridges | [17 — Scripting et exports](Tuto-17-Tuto-Scripting-Exports-Tests-Contribution) | [Scripting](API-Reference-00-Scripting-Contract) |
| API de langage et ajout de bridge | [23 — Étendre ou ajouter un bridge](Tuto-23-Tuto-Etendre-Ajouter-Bridge) | [Contrat de scripting](API-Reference-00-Scripting-Contract) |
| MPK expérimental | [09 — Explorer MPK](Tuto-09-Tuto-Creer-MPK) | [Format et limites](User-Guide-15-MPK) |
| Tests, documentation, CI et contribution | [17 — Vérifier et contribuer](Tuto-17-Tuto-Scripting-Exports-Tests-Contribution) | [Contribution](Contributing-01-Contributing) |

Les fonctions partielles, dont certains chemins TPU/FPGA, les bridges optionnels
et les architectures placeholders, sont abordées avec leur statut réel dans la
[carte de maturité](PROJECT-STATUS).

## Utiliser chaque atelier

1. Vérifier les prérequis et la disponibilité des données ou du matériel.
2. Lancer le cas minimal et conserver configuration et sorties.
3. Comparer au résultat attendu, puis réaliser les exercices.
4. Modifier un paramètre à la fois et expliquer l’effet observé.
5. Consulter la référence liée pour adapter l’atelier à son propre projet.

Les cas sans dataset valident le fonctionnement, pas la qualité d’un modèle
entraîné. Les recettes d’installation et les longues sessions d’entraînement
doivent être choisies pour votre environnement.

## Étapes suivantes

- [Installation et première configuration](Tuto-10-Tuto-Installation-Configuration)
- [Parcours détaillés par niveau](Getting-Started-06-Learning-Paths)
- [Index général](Home)
