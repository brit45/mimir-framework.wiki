# Tutoriels et parcours de maîtrise

Les tutoriels couvrent l’utilisation du framework et l’extension de son moteur.
Choisissez un niveau et un objectif, puis suivez les étapes, leurs vérifications
et les exercices. Chaque atelier précise ses besoins en données, checkpoints,
compilation et matériel.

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
3. [Écrire un script d’orchestration Lua](Tuto-03-Tuto-Coder-Script).
4. [Passer du registre au checkpoint sans dataset](Tuto-08-Tuto-Registre-Pipeline-Checkpoint).

Vous avez terminé lorsque vous distinguez architecture C++, configuration,
script de run et poids sauvegardés.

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

Vous avez terminé lorsque vous retrouvez les entrées, le tokenizer, les
métriques train/validation et le checkpoint d’un même run.

### Niveau 3 — Reproduire et comparer

1. [Rejouer le cycle d’apprentissage](Tuto-12-Tuto-Entrainement-Validation-Reprise-Inference)
   avec un seul changement de configuration.
2. [Mesurer mémoire, performances et routage](Tuto-15-Tuto-Memoire-Performances-Runtimes).
3. [Étudier les profils de compilation, AMP et DDP](Tuto-16-Tuto-Compilation-Portabilite-AMP-DDP).
4. [Automatiser scripts, exports et vérifications](Tuto-17-Tuto-Scripting-Exports-Tests-Contribution).

Vous avez terminé lorsque vous distinguez backend compilé, initialisé, annoncé
comme natif et réellement utilisé par une opération.

### Niveau 4 — Ajouter une architecture native

1. Lire le [contrat de définition](Devs-08-Architecture-Contract).
2. [Ajouter une classe dérivée de Model](Tuto-02-Tuto-Ajouter-Modele).
3. Étudier [couches, formes et connexions](Devs-02-Building-Models-And-Layers).
4. [Suivre le contrat d’une opération et de son backward](Tuto-05-Tuto-Ajouter-Op).
5. [Valider un VAEConv et son prior sans dataset](Tuto-07-Tuto-VAEConv-Sans-Dataset).

Vous avez terminé lorsque votre classe est créée par le registre, que les
gradients atteignent ses paramètres et qu’un checkpoint recharge ses résultats.

### Niveau 5 — Étendre le moteur

1. [Modifier ou ajouter un runtime](Tuto-04-Tuto-Modifier-Ou-Ajouter-Runtime).
2. [Implémenter et tester une opération](Tuto-05-Tuto-Ajouter-Op).
3. [Mesurer planner, mémoire et kernels](Tuto-15-Tuto-Memoire-Performances-Runtimes).
4. [Vérifier les configurations matérielles et distribuées](Tuto-16-Tuto-Compilation-Portabilite-AMP-DDP).
5. [Préparer les tests et la contribution](Tuto-17-Tuto-Scripting-Exports-Tests-Contribution).

Un résultat CPU ne valide pas un GPU. Une compilation AMP/DDP ne prouve pas que
le run les utilise. Les tutoriels séparent les preuves propres à chaque
environnement.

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
| Reprise, checkpoints et inférence | [12 — Apprentissage](Tuto-12-Tuto-Entrainement-Validation-Reprise-Inference) | [Checkpoints](User-Guide-08-Checkpoints) |
| Causal LM, Transformer, T5 et VAE texte | [13 — Familles](Tuto-13-Tuto-Familles-De-Modeles) | [Guide causal](User-Guide-12-Transformer-GPT) |
| Vision, VAEConv, convolutions 2D/3D/4D | [07 — VAEConv](Tuto-07-Tuto-VAEConv-Sans-Dataset) | [13 — Familles](Tuto-13-Tuto-Familles-De-Modeles) |
| Diffusion, Lumen et conditionnement | [13 — Familles](Tuto-13-Tuto-Familles-De-Modeles) | [Diffusion](User-Guide-13-Diffusion) |
| Viz, Htop, tips, rapports et projection 3D | [14 — Observation](Tuto-14-Tuto-Viz-Metriques-Diagnostic) | [Projection 3D](User-Guide-18-Projection-3D) |
| RAM, allocator et scratchpads | [15 — Mémoire](Tuto-15-Tuto-Memoire-Performances-Runtimes) | [Gestion mémoire](User-Guide-09-Memory) |
| Planner, calibration, fusion, benchmarks | [15 — Performances](Tuto-15-Tuto-Memoire-Performances-Runtimes) | [Planner](Architecture-Internals-22-Planning) |
| CPU/SIMD, Vulkan, OpenCL, CUDA et ROCm | [15 — Runtimes](Tuto-15-Tuto-Memoire-Performances-Runtimes) | [16 — Compilation](Tuto-16-Tuto-Compilation-Portabilite-AMP-DDP) |
| AMP, dtypes et DDP/MPI | [16 — AMP et DDP](Tuto-16-Tuto-Compilation-Portabilite-AMP-DDP) | [Variables d’environnement](API-Reference-22-Environment-Variables) |
| Layers et parité numérique | [05 — Opération](Tuto-05-Tuto-Ajouter-Op) | [Contrats des ops](Architecture-Internals-14-Layers-And-Ops) |
| Nouveaux backends et dispatcher | [04 — Runtime](Tuto-04-Tuto-Modifier-Ou-Ajouter-Runtime) | [Développement runtime](Devs-04-Runtime-Development) |
| SafeTensors, RawFolder, DebugJSON et bridges | [17 — Scripting et exports](Tuto-17-Tuto-Scripting-Exports-Tests-Contribution) | [Scripting](API-Reference-00-Scripting-Contract) |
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
