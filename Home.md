# Documentation Mímir (réécrite)

Version framework : **2.4.0**  
Révision documentation : **2026-03-15**

Cette documentation remplace l’ancienne doc (archivée dans [docs_archive/2026-02-14/](../docs_archive/2026-02-14/)).

Si tu as l’impression que “la doc n’explique rien”, commence par les 3 pages ci-dessous :

- [docs/01-Getting-Started/01-Quick-Start.md](Getting-Started-01-Quick-Start) (faire tourner un script + forward)
- [docs/02-User-Guide/02-Model-Lifecycle.md](User-Guide-02-Model-Lifecycle) (ordre des appels et pourquoi)
- [docs/03-API-Reference/19-Globals.md](API-Reference-19-Globals) (ce que le runtime injecte, alias, pièges)

## Index par tâche (guide rapide)

| Je veux… | Lis… | Lance… |
| --- | --- | --- |
| vérifier que l’environnement marche | [docs/01-Getting-Started/01-Quick-Start.md](Getting-Started-01-Quick-Start) | `./bin/mimir --lua scripts/templates/template_new_model.lua` |
| comprendre create/build/alloc/init | [docs/02-User-Guide/02-Model-Lifecycle.md](User-Guide-02-Model-Lifecycle) | `./bin/mimir --lua scripts/templates/template_new_model.lua` |
| apprendre à passer des arguments | [docs/02-User-Guide/06-Lua-Scripting.md](User-Guide-06-Lua-Scripting) | `./bin/mimir --lua scripts/training/ponyxl_ddpm_train.lua -- --help` |
| éviter les OOM et stabiliser les runs | [docs/02-User-Guide/09-Memory.md](User-Guide-09-Memory) | `./bin/mimir --lua scripts/benchmarks/benchmark_official.lua -- --safe --iters 1` |
| sauver/charger proprement | [docs/03-API-Reference/02-Serialization.md](API-Reference-02-Serialization) | `./bin/mimir --lua scripts/tests/test_serialization_smoke.lua` |

## Cheat sheet (conventions + champs importants)

### Conventions d’IO (noms de tenseurs)

| Nom | Type typique | Sens |
| --- | ---: | --- |
| `__input__` | float *ou* ids int (selon archi) | entrée par défaut |
| `text_ids` | ids int | entrée texte dédiée (NLP) |
| `x` | float | sortie principale (convention) |

### Champs de config Transformer (v2.4)

| Champ | Sens |
| --- | --- |
| `seq_len` | longueur de séquence traitée |
| `vocab_size` | taille du vocab |
| `d_model` | dimension embedding/model |
| `mlp_hidden` | hidden du MLP (FFN) |
| `num_layers` | nombre de blocs |
| `num_heads` | nombre de têtes |

### Legacy → moderne (scripts)

| Ancien | Nouveau | Pourquoi |
| --- | --- | --- |
| `max_seq_len` | `seq_len` | nom canonique registre |
| `d_ff` | `mlp_hidden` | explicite (FFN/MLP) |
| `embed_dim` | `d_model` | cohérent Transformer |

## 1) Démarrer (10 minutes)

- Quick start : [docs/01-Getting-Started/01-Quick-Start.md](Getting-Started-01-Quick-Start)
- Installer / compiler : [docs/01-Getting-Started/02-Installation.md](Getting-Started-02-Installation)
- CLI (binaire `mimir`) : [docs/01-Getting-Started/03-CLI.md](Getting-Started-03-CLI)
- Organisation du repo : [docs/01-Getting-Started/04-Repo-Layout.md](Getting-Started-04-Repo-Layout)
- Smoketest (valider l’environnement rapidement) : [docs/01-Getting-Started/05-Smoketest.md](Getting-Started-05-Smoketest)

## 2) Utiliser le framework

- Concepts essentiels : [docs/02-User-Guide/01-Core-Concepts.md](User-Guide-01-Core-Concepts)
- Workflow modèle (create/build/allocate/forward/backward) : [docs/02-User-Guide/02-Model-Lifecycle.md](User-Guide-02-Model-Lifecycle)
- Données & datasets : [docs/02-User-Guide/03-Data.md](User-Guide-03-Data)
- Entraînement : [docs/02-User-Guide/04-Training.md](User-Guide-04-Training)
- Inférence : [docs/02-User-Guide/05-Inference.md](User-Guide-05-Inference)
- Scripting Lua (args, globals) : [docs/02-User-Guide/06-Lua-Scripting.md](User-Guide-06-Lua-Scripting)
- Tokenizer & Encoder : [docs/02-User-Guide/07-Tokenizer-Encoder.md](User-Guide-07-Tokenizer-Encoder)
- Checkpoints / reprise : [docs/02-User-Guide/08-Checkpoints.md](User-Guide-08-Checkpoints)
- Mémoire (Allocator, MemoryGuard) : [docs/02-User-Guide/09-Memory.md](User-Guide-09-Memory)
- Scripts d’exemples : [docs/02-User-Guide/10-Examples.md](User-Guide-10-Examples)
- Tutoriel VAEText : [docs/02-User-Guide/11-VAEText.md](User-Guide-11-VAEText)
- Tutoriel Transformer/GPT : [docs/02-User-Guide/12-Transformer-GPT.md](User-Guide-12-Transformer-GPT)
- Tutoriel diffusion (PonyXL/SD3.5) : [docs/02-User-Guide/13-Diffusion.md](User-Guide-13-Diffusion)

## 3) Référence API

- Vue d’ensemble API Lua : [docs/03-API-Reference/00-API-Overview.md](API-Reference-00-API-Overview)
- Layers (statut, paramètres, compat) : [docs/03-API-Reference/01-Layers.md](API-Reference-01-Layers)
- Sérialisation (save/load, formats, checksums) : [docs/03-API-Reference/02-Serialization.md](API-Reference-02-Serialization)
- `Mimir.Model` : [docs/03-API-Reference/10-Model.md](API-Reference-10-Model)
- `Mimir.Architectures` : [docs/03-API-Reference/11-Architectures.md](API-Reference-11-Architectures)
- `Mimir.Tokenizer` : [docs/03-API-Reference/12-Tokenizer.md](API-Reference-12-Tokenizer)
- `Mimir.Dataset` : [docs/03-API-Reference/13-Dataset.md](API-Reference-13-Dataset)
- Mémoire / allocator : [docs/03-API-Reference/14-Memory.md](API-Reference-14-Memory)
- Visualisation & monitoring : [docs/03-API-Reference/15-Viz-Htop.md](API-Reference-15-Viz-Htop)
- Sérialisation (détaillé) : [docs/03-API-Reference/16-Serialization.md](API-Reference-16-Serialization)
- `Mimir.NeuroPulse` : [docs/03-API-Reference/17-NeuroPulse.md](API-Reference-17-NeuroPulse)
- `Mimir.Layers` (ops) : [docs/03-API-Reference/18-Layers-Module.md](API-Reference-18-Layers-Module)
- Globals & aliases : [docs/03-API-Reference/19-Globals.md](API-Reference-19-Globals)
- Mapping Lua ↔ C++ (sommaire) : [docs/03-API-Reference/20-Lua-API-Cpp-Mapping.md](API-Reference-20-Lua-API-Cpp-Mapping)

## 4) Internals (comment ça marche)

- Index internals (étendu) : [docs/04-Architecture-Internals/00-Internals-Index.md](Architecture-Internals-00-Internals-Index)
- Moteur d’exécution : [docs/04-Architecture-Internals/01-Engine-Overview.md](Architecture-Internals-01-Engine-Overview)
- Mémoire & allocateur : [docs/04-Architecture-Internals/02-Memory.md](Architecture-Internals-02-Memory)
- Backends hardware (CPU/Vulkan/OpenCL) : [docs/04-Architecture-Internals/03-Hardware-Backends.md](Architecture-Internals-03-Hardware-Backends)
- Monitoring (Htop/SFML/threads) : [docs/04-Architecture-Internals/04-Monitoring-Htop-Visualizer.md](Architecture-Internals-04-Monitoring-Htop-Visualizer)
- AdvancedRAMManager (cache/compression/spill) : [docs/04-Architecture-Internals/05-AdvancedRAMManager.md](Architecture-Internals-05-AdvancedRAMManager)
- Classe `Model` (C++) : [docs/04-Architecture-Internals/10-Model-Class.md](Architecture-Internals-10-Model-Class)
- Helpers C++ (`Helpers.hpp`) : [docs/04-Architecture-Internals/11-Helpers.md](Architecture-Internals-11-Helpers)
- Stockage `tensor` + alloc dynamique : [docs/04-Architecture-Internals/12-Tensor-Storage.md](Architecture-Internals-12-Tensor-Storage)
- Autograd / gradients / backward : [docs/04-Architecture-Internals/13-Autograd-Gradients.md](Architecture-Internals-13-Autograd-Gradients)
- Layers / `LayerOps` / layouts : [docs/04-Architecture-Internals/14-Layers-And-Ops.md](Architecture-Internals-14-Layers-And-Ops)
- Sérialisation (implémentation) : [docs/04-Architecture-Internals/15-Serialization-Internals.md](Architecture-Internals-15-Serialization-Internals)
- Tokenizer / Encoder (implémentation) : [docs/04-Architecture-Internals/16-Tokenizer-Encoder-Internals.md](Architecture-Internals-16-Tokenizer-Encoder-Internals)
- Bindings Lua (implémentation) : [docs/04-Architecture-Internals/17-Lua-Bindings-Internals.md](Architecture-Internals-17-Lua-Bindings-Internals)
- RuntimeAllocator / scratchpads : [docs/04-Architecture-Internals/18-RuntimeAllocator-And-Scratchpads.md](Architecture-Internals-18-RuntimeAllocator-And-Scratchpads)
- Registre modèles / builders : [docs/04-Architecture-Internals/19-Models-Registry-And-Builders.md](Architecture-Internals-19-Models-Registry-And-Builders)
- CLI / entry points : [docs/04-Architecture-Internals/20-CLI-EntryPoints.md](Architecture-Internals-20-CLI-EntryPoints)

## 5) Performance

- Performance & tuning CPU : [docs/05-Advanced/01-Performance.md](Advanced-01-Performance)
- Debug & stabilité numérique : [docs/05-Advanced/02-Debugging.md](Advanced-02-Debugging)
- LLM (état / manque / roadmap) : [docs/05-Advanced/03-LLM-Readiness.md](Advanced-03-LLM-Readiness)
- Carte du code source (C/C++, fichier par fichier) : [docs/05-Advanced/04-Source-Code-Map.md](Advanced-04-Source-Code-Map)

## 6) Contribution

- Contribuer : [docs/06-Contributing/01-Contributing.md](Contributing-01-Contributing)

## Convention de noms

- `__input__` : entrée float par défaut (ou ids int selon l’archi)
- `text_ids` : entrée ids int pour les architectures NLP qui consomment un Embedding
- `x` : sortie float principale du modèle (convention dans les architectures)

## Où est la “vérité” ?

- API Lua exportée : [src/LuaScripting.cpp](../src/LuaScripting.cpp)
- Moteur et exécution des layers : [src/Model.cpp](../src/Model.cpp)
- Registre des architectures : [src/Models/Registry/ModelArchitectures.cpp](../src/Models/Registry/ModelArchitectures.cpp)
- Tokenizer/Encoder : [src/Tokenizer.cpp](../src/Tokenizer.cpp), [src/Encoder.cpp](../src/Encoder.cpp)
