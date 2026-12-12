# Parcours par niveau de compétence

Ces parcours accompagnent la découverte, l’utilisation autonome et le
développement du framework. Le [catalogue des tutoriels](Tuto-00-INDEX)
permet aussi de choisir un aspect précis et sa
[matrice de couverture](Tuto-00-INDEX#couverture-des-demandes-et-progression).
Le parcours débutant mène au premier run ; le parcours intermédiaire apprend
à l’observer et le reproduire ; les parcours avancé et expert développent
les classes, opérations, runtimes et bridges.

Les architectures DL sont définies en C/C++ dans une classe dérivée de `Model`.
JavaScript permet aussi de composer des prototypes avec `nn.Module` et
`nn.Sequential` ; le moteur natif valide et exécute leur graphe. Lua et JSON
pilotent la configuration et l’exécution des modèles du registre. MPK conserve
l’architecture sans les poids, avec une prise en charge partielle des graphes. Consultez le
[contrat des architectures](Devs-08-Architecture-Contract).

## Sur cette page

- [Choisir un parcours](#choisir-un-parcours)
- [Niveau 1 — Démarrer sans dataset](#niveau-1--démarrer-sans-dataset)
- [Prototyper une architecture en JavaScript](#prototyper-une-architecture-en-javascript)
- [Niveau 2 — Réaliser un cycle d’apprentissage](#niveau-2--réaliser-un-cycle-dapprentissage)
- [Niveau 3 — Maîtriser les ressources et la reproductibilité](#niveau-3--maîtriser-les-ressources-et-la-reproductibilité)
- [Niveau 4 — Développer une architecture native](#niveau-4--développer-une-architecture-native)
- [Niveau 5 — Contribuer au moteur](#niveau-5--contribuer-au-moteur)
- [Choisir un atelier d’extension](#choisir-un-atelier-dextension)

## Choisir un parcours

| Niveau | Vous savez déjà | Votre prochaine réalisation |
| --- | --- | --- |
| 1 — Débutant | Utiliser un terminal | Lancer et inspecter un modèle du registre sans dataset. |
| 2 — Pratiquant | Modifier une configuration | Préparer un corpus et observer un entraînement validé. |
| 3 — Intermédiaire autonome | Entraîner et reprendre | Reproduire, mesurer et comparer des runs et leurs rapports. |
| 4 — Avancé, développeur modèle | Lire C++ et les formes de tenseurs | Ajouter une classe dérivée de `Model`, une loss et leurs tests. |
| 5 — Expert, développeur moteur | Écrire un backward ou un kernel | Étendre runtimes, opérations, interfaces ou bridges avec leurs preuves. |

## Niveau 1 — Démarrer sans dataset

Suivez [installation et configuration](Tuto-10-Tuto-Installation-Configuration),
puis le [framework en trois étapes](Tuto-01-Cours-Framework-3-Etapes).
Depuis la racine du dépôt, avec le binaire compilé :

```bash
./run_mimir.sh --help
./run_mimir.sh --lua scripts/lua/tools/inspect_architectures.lua -- --show-archs
```

Écrivez ensuite [votre script Lua avec un entraînement synthétique](Tuto-03-Tuto-Coder-Script),
puis déplacez ses choix dans le [fichier de configuration](Tuto-10-Tuto-Installation-Configuration).
Terminez par [du registre au checkpoint](Tuto-08-Tuto-Registre-Pipeline-Checkpoint).
Vous devez pouvoir expliquer la différence entre architecture, configuration,
script et checkpoint. Aucun benchmark volumineux n’est nécessaire.

Exercice : inspectez `basic_mlp`, changez une dimension dans sa configuration et
retrouvez l’effet sur ses paramètres. Le builder C++ reste la source du graphe.

## Prototyper une architecture en JavaScript

Pour coder les couches et les connexions dans votre script, suivez
[l’atelier architecture JavaScript](Tuto-18-Tuto-Architecture-JavaScript).
Il couvre `nn.Sequential`, les sous-classes de `nn.Module`, le calcul des
gradients, l’export MPK par appel natif et le rechargement des poids séparés.
Le parcours utilise FLOAT32 et des formes fixes ; les calculs restent dans
les runtimes C++. Consultez la
[référence du bridge JS](API-Reference-21-JavaScript-API) pour les limites
des couches et du modèle actif unique.

## Niveau 2 — Réaliser un cycle d’apprentissage

1. Préparez les données avec [l’atelier tokenizer et modalités](Tuto-11-Tuto-Donnees-Tokenizer).
2. Effectuez [entraînement, validation, reprise et inférence](Tuto-12-Tuto-Entrainement-Validation-Reprise-Inference).
3. Lisez les métriques avec [Viz et diagnostic](Tuto-14-Tuto-Viz-Metriques-Diagnostic).
4. Comparez les besoins des [familles de modèles](Tuto-13-Tuto-Familles-De-Modeles).
5. Essayez le [petit entraînement SGD](Tuto-19-Tuto-Ajouter-Optimiseur)
   et comparez les [losses natives](Tuto-20-Tuto-Ajouter-Loss-Reconstruction),
   avant d’aborder leurs extensions C++.
6. Configurez un [suivi HTOP/Viz](Tuto-21-Tuto-Modifier-HTOP-Viz).

Critère de passage : retrouver entrées, tokenizer, courbes train et validation
et checkpoint d’un même run. Une reprise conserve paramètres et topologie, puis
avance le compteur d’optimisation.

Exercice : comparez deux petits runs avec le même seed et un seul changement de
learning rate. Distinguez le fonctionnement technique de la qualité du texte
produit sur un corpus d’exercice.

## Niveau 3 — Maîtriser les ressources et la reproductibilité

Travaillez [mémoire, performances et routage](Tuto-15-Tuto-Memoire-Performances-Runtimes),
puis [compilation, AMP et DDP](Tuto-16-Tuto-Compilation-Portabilite-AMP-DDP).
Produisez ensuite un [rapport HTML, Markdown et texte](Tuto-22-Tuto-Generer-Lire-Rapports),
puis comparez ses courbes, son graphe et les artefacts dont il provient.
Terminez par [scripts, exports et vérifications](Tuto-17-Tuto-Scripting-Exports-Tests-Contribution).

Critère de passage : reproduire un résultat avec ses fichiers, mesurer
forward/backward/optimiseur et montrer le backend choisi. Vous devez aussi
distinguer une courbe d’entraînement d’une validation indépendante et retrouver
le checkpoint du rapport. Un gain de temps doit
être comparé à configuration et précision équivalentes.

Exercice : observez un petit modèle sur CPU puis, si disponible, sur un GPU.
Expliquez le coût des transferts et tout repli CPU. L’absence de GPU ne bloque
pas le parcours CPU ; indiquez la limite de votre preuve.

## Niveau 4 — Développer une architecture native

1. Lisez le [contrat d’architecture](Devs-08-Architecture-Contract).
2. Suivez [l’ajout d’un modèle](Tuto-02-Tuto-Ajouter-Modele).
3. Étudiez [layers et connexions C++](Devs-02-Building-Models-And-Layers).
4. Vérifiez [les opérations et leurs gradients](Tuto-05-Tuto-Ajouter-Op).
5. Intégrez une [loss de reconstruction](Tuto-20-Tuto-Ajouter-Loss-Reconstruction)
   ou un [optimiseur](Tuto-19-Tuto-Ajouter-Optimiseur), en vérifiant
   formule, état et reprise au-delà du choix d’un nom.

Votre livraison comprend une classe `MyModel : public Model`, sa configuration,
son entrée de registre, ses scripts d’orchestration et ses tests. Un script Lua
qui empile des couches n’est pas une livraison conforme à ce contrat.

Exercice : remplacez une activation dans une classe native d’exercice, puis
vérifiez formes, gradients et sauvegarde/rechargement. Explorez ensuite
[MPK](Tuto-09-Tuto-Creer-MPK) pour comprendre son format, en gardant son
statut expérimental distinct du chemin natif.

## Niveau 5 — Contribuer au moteur

Suivez [le tutoriel runtime](Tuto-04-Tuto-Modifier-Ou-Ajouter-Runtime) et
[l’ajout d’une opération](Tuto-05-Tuto-Ajouter-Op), puis étudiez
calibration, budgets mémoire et fusion dans
[l’atelier performances](Tuto-15-Tuto-Memoire-Performances-Runtimes).

Critère de passage : dispatcher et routeur branchés, entrées invalides refusées
sans publication partielle, tests de sorties, gradients et paramètres après
mise à jour. Chaque backend annoncé doit disposer de sa preuve d’exécution.

Exercice : implémentez une référence CPU, puis une variante GPU. Mesurez les
deux et justifiez la tolérance numérique. Conservez un repli explicite pour les
formes ou la précision non prises en charge.

Pour travailler sur les outils et les API, suivez ensuite
[la modification de HTOP/Viz](Tuto-21-Tuto-Modifier-HTOP-Viz) ou
[l’extension et l’ajout d’un bridge](Tuto-23-Tuto-Etendre-Ajouter-Bridge).
Une métrique, un réglage et une commande de bridge ont chacun un producteur,
un consommateur et un contrat d’erreur à vérifier. L’atelier
[rapports](Tuto-22-Tuto-Generer-Lire-Rapports) complète ce parcours par
la provenance des artefacts et l’export pendant un entraînement.

## Choisir un atelier d’extension

Les niveaux se choisissent aussi par sujet. Vous pouvez utiliser les fonctions
existantes avant de modifier le moteur. Les noms pédagogiques SignSGD,
LogCosh et TutorialCube sont à intégrer pendant leurs exercices ; ils ne sont
pas annoncés comme disponibles avant ce travail.

| Atelier | Débutant / intermédiaire | Avancé / expert |
| --- | --- | --- |
| [03 — Script Lua](Tuto-03-Tuto-Coder-Script) et [10 — Configuration](Tuto-10-Tuto-Installation-Configuration) | Exécuter un run synthétique, lire les arguments et écrire JSON | Conserver les priorités, la reprise et les erreurs observables |
| [02 — Classe de modèle](Tuto-02-Tuto-Ajouter-Modele) | Relier la configuration à la classe enregistrée | Construire, enregistrer, entraîner et recharger sa classe |
| [04 — Runtime](Tuto-04-Tuto-Modifier-Ou-Ajouter-Runtime) | Suivre Add et router un prototype CPU | Intégrer le backend et prouver son exécution matérielle |
| [05 — Opération de layer](Tuto-05-Tuto-Ajouter-Op) | Définir les valeurs, le backward et la différence finie | Relier modèle, stockage, formats et runtimes |
| [19 — Optimiseur](Tuto-19-Tuto-Ajouter-Optimiseur) | Utiliser SGD et suivre état/scheduler | Ajouter SignSGD et sa reprise, refuser les devices sans kernel |
| [20 — Loss de reconstruction](Tuto-20-Tuto-Ajouter-Loss-Reconstruction) | Comparer les pertes et leurs gradients natifs | Ajouter LogCosh, sa réduction et ses choix d’interface |
| [21 — HTOP/Viz](Tuto-21-Tuto-Modifier-HTOP-Viz) | Configurer le suivi et publier une métrique | Ajouter réglage, rendu et événements |
| [22 — Rapports](Tuto-22-Tuto-Generer-Lire-Rapports) | Générer les formats et lire courbes/graphe | Vérifier les artefacts, leur provenance et l’export en cours de run |
| [23 — Bridges](Tuto-23-Tuto-Etendre-Ajouter-Bridge) | Utiliser et suivre un appel existant | Ajouter son contrat natif et ses adaptateurs ou créer un bridge |

Choisissez un seul résultat mesurable à la fois. Une réussite de l’oracle
mathématique ne valide pas encore le routage, la sauvegarde, l’interface ou le
port GPU ; chaque atelier indique la preuve supplémentaire à produire.

## Où trouver la référence

| Question | Source |
| --- | --- |
| Quelles architectures existent ? | `src/Models/Registry/ModelArchitectures.cpp` |
| Qui définit le graphe ? | La classe dérivée sous `src/Models/`, ou les modules JS construits en graphe natif par `Mimir.nn` |
| Quelle API de script est disponible ? | `src/scriptings/Lua/luaScripting/` et `ide/lua/mimir-api.lua` |
| Comment sont lus les arguments ? | `scripts/lua/modules/args.lua` et global standard `arg` |
| Quel runtime exécute une couche ? | `src/runtimes/RuntimeRouter.cpp` et les traces du run |
| Où sont les calculs CPU ? | `src/runtimes/cpu/RuntimeLayerDispatch.hpp` et ses kernels |
| Comment sont restaurés les poids ? | `src/Serialization/` et le résolveur du script |

## Étapes suivantes

- [Catalogue et couverture par aspect](Tuto-00-INDEX)
- [Smoketest](Getting-Started-05-Smoketest)
- [Index général](Home)
