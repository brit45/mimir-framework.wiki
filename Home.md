# Documentation Mímir 3.x

Mímir est un framework C++ de construction, d'entraînement et d'exécution de
modèles, pilotable depuis Lua et les bridges natifs. JavaScript permet aussi
de composer des architectures dans le script. La documentation permet
de lancer un premier modèle, puis d’approfondir le moteur, les
runtimes et les extensions sans changer de conventions en cours de route.

> **Note**
> Cette documentation décrit la branche 3.x actuelle. L'ancienne documentation
> est conservée dans `docs_archive/` à titre historique, mais ne doit pas être
> utilisée comme référence d'API.

## Sur cette page

- [Commencer ici](#commencer-ici)
- [Prologue](#prologue)
- [Bien démarrer](#bien-démarrer)
- [Concepts d'architecture](#concepts-darchitecture)
- [Les bases](#les-bases)
- [Modèles](#modèles)
- [API et bridges](#api-et-bridges)
- [Runtimes et matériel](#runtimes-et-matériel)
- [Aller plus loin](#aller-plus-loin)
- [Développement et extension](#développement-et-extension)
- [Doctypes C/C++](#doctypes-cc)
- [Tutoriels](#tutoriels)
- [Conventions essentielles](#conventions-essentielles)
- [Étapes suivantes](#étapes-suivantes)

## Commencer ici

Si vous découvrez Mímir, suivez ces pages dans l'ordre :

1. [Installation](Getting-Started-02-Installation)
2. [Démarrage rapide](Getting-Started-00-GET-STARTED)
3. [Concepts essentiels](User-Guide-01-Core-Concepts)
4. [Cycle de vie d'un modèle](User-Guide-02-Model-Lifecycle)
5. [Scripting Lua](User-Guide-06-Lua-Scripting)

Pour choisir un parcours adapté à votre expérience, consultez les
[parcours d'apprentissage](Getting-Started-06-Learning-Paths).
Pour construire l’architecture dans votre script, commencez par
[le tutoriel JavaScript : modules, gradients et export MPK](Tuto-18-Tuto-Architecture-JavaScript).

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
  -DMIMIR_VIZ_BACKEND=NONE -DENABLE_VULKAN=OFF -DENABLE_OPENCL=OFF
cmake --build build --parallel 2
./run_mimir.sh --lua scripts/lua/examples/inspect_vae_conv.lua
```

## Prologue

- [État réel du projet et matrice de maturité](PROJECT-STATUS)
- [Philosophie du framework](Framework-Philosophy)
- [Guide de style de la documentation](STYLE)
- [Notes de version](https://github.com/brit45/mimir-framework/blob/develop/CHANGELOG.md)
- [Guide de contribution](Contributing-01-Contributing)

## Bien démarrer

- [Démarrage rapide](Getting-Started-00-GET-STARTED)
- [Première exécution](Getting-Started-01-Quick-Start)
- [Installation et compilation](Getting-Started-02-Installation)
- [Bibliothèque C++ et intégration CMake](Getting-Started-07-Library)
- [Bare metal : matériel, consoles et pilotes statiques](Getting-Started-08-Baremetal)
- [Interface en ligne de commande](Getting-Started-03-CLI)
- [Organisation du projet](Getting-Started-04-Repo-Layout)
- [Valider l'installation](Getting-Started-05-Smoketest)
- [Parcours par niveau](Getting-Started-06-Learning-Paths)

## Concepts d'architecture

- [Vue d'ensemble du moteur](Architecture-Internals-01-Engine-Overview)
- [Cycle de vie d'un modèle](User-Guide-02-Model-Lifecycle)
- [Classe `Model`](Architecture-Internals-10-Model-Class)
- [Registre et builders](Architecture-Internals-19-Models-Registry-And-Builders)
- [Planification de l'exécution](Architecture-Internals-22-Planning)
- [Autograd et gradients](Architecture-Internals-13-Autograd-Gradients)
- [Formules des layers et audit des runtimes](Architecture-Internals-23-Layer-Formula-Audit)
- [Schémas : contexte, sources et régénération](graphs-README)

## Les bases

- [Concepts essentiels](User-Guide-01-Core-Concepts)
- [Données et datasets](User-Guide-03-Data)
- [Atelier d’annotation de datasets](https://github.com/brit45/mimir-framework/blob/develop/annotator/README.md)
- [Entraînement](User-Guide-04-Training)
- [Inférence](User-Guide-05-Inference)
- [Scripting Lua](User-Guide-06-Lua-Scripting)
- [Composer une architecture en JavaScript](Tuto-18-Tuto-Architecture-JavaScript)
- [Tokenizer et encodeur](User-Guide-07-Tokenizer-Encoder)
- [Configuration pilotée par fichier](User-Guide-08-Config-Driven-Scripting)
- [Checkpoints](User-Guide-08-Checkpoints)
- [Gestion de la mémoire](User-Guide-09-Memory)
- [Scripts et exemples](User-Guide-10-Examples)
- [Packages d’architecture MPK](User-Guide-15-MPK)
- [Rapports Show-Graph et métriques](User-Guide-16-Show-Graph-Metrics)
- [Projection 3D des poids et activations](User-Guide-18-Projection-3D)

## Modèles

- [Registre des architectures](API-Reference-11-Architectures)
- [VAE texte : fenêtres, cache, reprise et logits](User-Guide-11-VAEText)
- [Encodeur T5 pour Lumen](User-Guide-16-T5)
- [Transformer et GPT](User-Guide-12-Transformer-GPT)
- [Modèles de diffusion](User-Guide-13-Diffusion)
- [VAE convolutionnel](User-Guide-14-VAEConv)

<a id="référence-de-lapi-lua"></a>

## API et bridges

- [Vue d'ensemble](API-Reference-00-API-Overview)
- [Contrat du système de scripting](API-Reference-00-Scripting-Contract)
- [Variables globales et alias](API-Reference-19-Globals)
- [`Mimir.Model`](API-Reference-10-Model)
- [Adaptateurs LoRA et DoRA](API-Reference-26-LoRA-DoRA)
- [Samplers et schedulers de diffusion](API-Reference-25-Diffusion-Sampling)
- [Parité des bridges et stubs IDE](API-Reference-27-Bridge-Parity)
- [`Mimir.Architectures`](API-Reference-11-Architectures)
- [`Mimir.Layers`](API-Reference-18-Layers-Module)
- [Catalogue des types de layers](API-Reference-01-Layers)
- [`Mimir.Tokenizer`](API-Reference-12-Tokenizer)
- [`Mimir.Dataset`](API-Reference-13-Dataset)
- [`Mimir.IO`](API-Reference-21-IO)
- [Mémoire](API-Reference-14-Memory)
- [Visualisation et monitoring](API-Reference-15-Viz-Htop)
- [Interfaces Viz : SFML, Qt, GTK, Web](User-Guide-17-Viz-Backends)
- [Sérialisation : formats et cycle de sauvegarde](API-Reference-02-Serialization)
- [Sérialisation : options, ONNX et imports externes](API-Reference-16-Serialization)
- [Variables d'environnement](API-Reference-22-Environment-Variables)
- [Bridge JavaScript](API-Reference-21-JavaScript-API)
- [Bridge Rust](API-Reference-23-Rust-API)
- [Bridge C#](API-Reference-24-CSharp-API)
- [Helpers IDE centralisés](https://github.com/brit45/mimir-framework/blob/develop/ide/README.md)
- [Correspondance Lua vers C++](API-Reference-20-Lua-API-Cpp-Mapping)

## Runtimes et matériel

- [Compilation native, BIOS/UEFI, ARM64 et RISC-V](https://github.com/brit45/mimir-framework/blob/develop/firmware/README.md)
- [Backends matériels](Architecture-Internals-03-Hardware-Backends)
- [Runtimes GPU](Architecture-Internals-21-GPU-Runtimes)
- [Accélération GPU](Advanced-05-GPU-Acceleration)
- [Étude du runtime FPGA iCESugar Pro](Advanced-06-FPGA-iCESugar-Pro-Runtime-Study)
- [Runtime allocator et scratchpads](Architecture-Internals-18-RuntimeAllocator-And-Scratchpads)
- [Développer un runtime](Devs-04-Runtime-Development)

Le routeur essaie les backends disponibles dans cet ordre : ROCm, CUDA,
Vulkan, OpenCL, TPU si sa session est fournie, puis CPU. Le support déclaré d'une opération ne garantit pas
qu'elle possède un kernel GPU spécialisé ; les pages runtime distinguent ces
deux notions.

La couverture effective dépend du backend, du type de couche et de sa
configuration. Les [convolutions 3D/4D et variantes SIMD CPU](Architecture-Internals-14-Layers-And-Ops)
sont décrites avec leurs conventions et leurs vérifications.
Les [primitives issues de Primer](Architecture-Internals-14-Layers-And-Ops)
ajoutent 18 types, dont `SquaredReLU`, les réductions par axe, les comparaisons
min/max et le masque triangulaire. Leurs contrats incluent les gradients, les
domaines numériques et les conditions de repli CPU ; l’[API Lua des layers](API-Reference-18-Layers-Module)
permet de les inspecter dans le modèle courant.
[NMS](API-Reference-01-Layers#contrat-de-nms) possède un backward
stop-gradient sur CPU, CUDA, Vulkan et OpenCL. Les kernels de référence GPU
complètent la couverture ; ils ne garantissent pas une amélioration de vitesse.

## Aller plus loin

- [Performance](Advanced-01-Performance)
- [Préchargement et conversion anticipée des datasets](API-Reference-13-Dataset#préchargement-en-arrière-plan)
- [Mesures des projections, attentions et runtimes](Architecture-Internals-Runtime-Dimensions-20261112)
- [Mesures du lecteur de dataset](Architecture-Internals-Runtime-Dataset-Prefetch-20261112)
- [Benchmarks Colab : profils, runtimes et mesures](Advanced-07-Colab-Benchmarks)
- [Débogage et stabilité numérique](Advanced-02-Debugging)
- [État de préparation LLM](Advanced-03-LLM-Readiness)
- [Carte du code source](Advanced-04-Source-Code-Map)
- [Internals de la mémoire](Architecture-Internals-02-Memory)
- [Layers et opérations](Architecture-Internals-14-Layers-And-Ops)
- [Sérialisation interne](Architecture-Internals-15-Serialization-Internals)
- [Bindings Lua internes](Architecture-Internals-17-Lua-Bindings-Internals)

## Développement et extension

- [Guide développeur](Devs-00-INDEX)
- [Construire des modèles et des layers](Devs-02-Building-Models-And-Layers)
- [Configuration et registre](Devs-03-Config-And-Registry)
- [Contrat du système de scripting](Devs-05-Scripting-System-Contract)
- [Ajouter une architecture et ses outils](Contributing-02-New-Architecture-And-Tools)
- [Étendre modèles, runtimes et fonctionnalités](Contributing-03-Extending-Models-Runtimes-And-Features)
- [Ajouter une entrée de scripting](Contributing-04-Tutorial-Add-Python-Scripting-Entry)
- [Préparer une publication GitHub](Contributing-05-Publishing-GitHub)

## Doctypes C/C++

La section [Doctypes C/C++ : prototypes et contrats du moteur](Doctypes-00-INDEX)
explique comment lire les déclarations, les paramètres, les retours et la durée
de vie des objets qui composent le moteur.

- [Lire les prototypes et suivre les types](Doctypes-00-INDEX)
- [Rechercher une classe par son nom](Doctypes-catalogue-classes)
- [Périmètre et catalogue par fichier](Doctypes-catalogue-index)
- [Modèles, couches et tenseurs](Doctypes-01-Model-Layer-Tensor)
- [Runtimes et planification](Doctypes-02-Runtimes-Planning)
- [Scripting et sérialisation](Doctypes-03-Scripting-Serialization)

## Tutoriels

- [Tous les tutoriels : cinq niveaux et couverture par aspect](Tuto-00-INDEX)
- [Le framework en trois étapes](Tuto-01-Cours-Framework-3-Etapes)
- [Ajouter un modèle](Tuto-02-Tuto-Ajouter-Modele)
- [Écrire un script Lua](Tuto-03-Tuto-Coder-Script)
- [Ajouter ou modifier un runtime](Tuto-04-Tuto-Modifier-Ou-Ajouter-Runtime)
- [Ajouter une opération](Tuto-05-Tuto-Ajouter-Op)
- [Parcours complet](Tuto-06-Parcours-Complet-Framework)
- [Valider VAEConv sans dataset](Tuto-07-Tuto-VAEConv-Sans-Dataset)
- [Du registre au checkpoint](Tuto-08-Tuto-Registre-Pipeline-Checkpoint)
- [Créer et inspecter un package MPK](Tuto-09-Tuto-Creer-MPK)
- [Installation et configuration](Tuto-10-Tuto-Installation-Configuration)
- [Données et tokenizer](Tuto-11-Tuto-Donnees-Tokenizer)
- [Entraînement, validation, reprise et inférence](Tuto-12-Tuto-Entrainement-Validation-Reprise-Inference)
- [Familles de modèles et workflows](Tuto-13-Tuto-Familles-De-Modeles)
- [Viz, métriques et diagnostic](Tuto-14-Tuto-Viz-Metriques-Diagnostic)
- [Mémoire, performances et runtimes](Tuto-15-Tuto-Memoire-Performances-Runtimes)
- [Compilation, portabilité, AMP et DDP](Tuto-16-Tuto-Compilation-Portabilite-AMP-DDP)
- [Scripting, exports, tests et contribution](Tuto-17-Tuto-Scripting-Exports-Tests-Contribution)
- [Architecture JavaScript : composition, apprentissage et export MPK](Tuto-18-Tuto-Architecture-JavaScript)

## Conventions essentielles

Les architectures DL sont écrites en C/C++ dans une classe dérivée de `Model`.
Les prototypes JavaScript utilisent aussi `nn.Module` ou `nn.Sequential` pour
décrire un graphe validé et exécuté par le moteur natif. Lua et JSON pilotent
les architectures du registre. MPK conserve l’architecture sans ses poids,
avec une prise en charge partielle des graphes. Le
[contrat des architectures](Devs-08-Architecture-Contract) est commun à
tous les niveaux des tutoriels.

| Nom | Rôle |
| --- | --- |
| `__input__` | Entrée par défaut, sous forme de flottants ou d'identifiants selon l'architecture |
| `text_ids` | Entrée d'identifiants dédiée aux architectures de texte |
| `x` | Sortie principale conventionnelle |

Les sources de vérité sont le
[registre des architectures](https://github.com/brit45/mimir-framework/blob/develop/src/Models/Registry/ModelArchitectures.cpp),
les [bindings Lua](https://github.com/brit45/mimir-framework/blob/develop/src/scriptings/Lua/luaScripting/LuaScripting.cpp), la
[classe Model](https://github.com/brit45/mimir-framework/blob/develop/src/Model.cpp) et les implémentations de
[runtimes](https://github.com/brit45/mimir-framework/tree/develop/src/runtimes).

## Étapes suivantes

Pour une première utilisation, poursuivez avec le
[démarrage rapide](Getting-Started-00-GET-STARTED). Pour contribuer au
moteur, commencez par la [vue d'ensemble interne](Architecture-Internals-00-Internals-Index).
