# Documentation Mímir (réécrite)

Version framework : **3.1.0**  
Révision documentation : **2026-07-01**

Cette documentation remplace l’ancienne doc (archivée dans [docs_archive/2026-02-14/](../docs_archive/2026-02-14/)).

Guide de style documentation : [docs/00-STYLE.md](STYLE)

Philosophie du projet : [docs/00-Framework-Philosophy.md](Framework-Philosophy)

---

## Schémas SVG recommandés

Pour accélérer la compréhension, voici les schémas les plus utiles:

![Vue framework](graphs/00_framework_overview.svg)

![Workflow Lua JSON CLI](graphs/04_workflow_lua_json_cli.svg)

![Lifecycle modèle](graphs/03_model_lifecycle.svg)

![Inspection et export](graphs/10_inspection_export.svg)

---

## 🚀 NOUVEAU — Démarrage rapide (5-10 min)

**👉 Si tu débutes, commence ICI :**

→ **[🚀 GET STARTED](Getting-Started-00-GET-STARTED)** — Démarrage rapide en 5 étapes

- Vérifier les prérequis
- Compiler le framework
- Exécuter un test rapide
- Créer ton premier modèle
- Sauvegarder un checkpoint

Puis lis dans cet ordre :

1. [Compilation & dépendances détaillées](Getting-Started-02-Installation) (si problèmes de build)
2. [Cycle de vie d'un modèle](User-Guide-02-Model-Lifecycle) (comprendre create/allocate/init/forward)
3. [API Lua de base](API-Reference-19-Globals) (ce que le runtime injecte)
4. [Contrat de scripting officiel](API-Reference-00-Scripting-Contract) (spec commune des bridges)

---

## 📚 Documentation complète par section

## Index par tâche (guide rapide)

- Vérifier que l’environnement marche
  - Lis : [docs/01-Getting-Started/01-Quick-Start.md](Getting-Started-01-Quick-Start)
  - Lance :

```bash
./bin/mimir --lua scripts/templates/template_new_model.lua
```

- Bootstrap Linux rapide (deps + CMake)
  - Lis : [docs/01-Getting-Started/02-Installation.md](Getting-Started-02-Installation)
  - Lance :

```bash
./config.sh
cmake --build build -j"$(nproc)"
```

- Comprendre create/build/alloc/init
  - Lis : [docs/02-User-Guide/02-Model-Lifecycle.md](User-Guide-02-Model-Lifecycle)
  - Lance :

```bash
./bin/mimir --lua scripts/templates/template_new_model.lua
```

- Démarrer rapidement avec la Pipeline API (v3.0+)
  - Lis : [docs/02-User-Guide/06-Lua-Scripting.md](User-Guide-06-Lua-Scripting)
  - Lance :

```bash
./bin/mimir --lua scripts/templates/template_pipeline_only.lua
./bin/mimir --lua scripts/templates/template_pipeline_args.lua -- --no-train
```

- Apprendre à passer des arguments
  - Lis : [docs/02-User-Guide/06-Lua-Scripting.md](User-Guide-06-Lua-Scripting)
  - Lance :

```bash
./bin/mimir --lua scripts/training/ponyxl_ddpm_train.lua -- --help
```

- Éviter les OOM et stabiliser les runs
  - Lis : [docs/02-User-Guide/09-Memory.md](User-Guide-09-Memory)
  - Lance :

```bash
./bin/mimir --lua scripts/benchmarks/benchmark_official.lua -- --safe --iters 1
```

- Sauver/charger proprement
  - Lis : [docs/03-API-Reference/02-Serialization.md](API-Reference-02-Serialization)
  - Lance :

```bash
./bin/mimir --lua scripts/tests/test_serialization_smoke.lua
```

## Cheat sheet (conventions + champs importants)

### Conventions d’IO (noms de tenseurs)

| Nom | Type typique | Sens |
| --- | ---: | --- |
| `__input__` | float *ou* ids int (selon archi) | entrée par défaut |
| `text_ids` | ids int | entrée texte dédiée (NLP) |
| `x` | float | sortie principale (convention) |

### Champs de config Transformer (v3.0+)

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

Parcours conseillé si tu reviens sur le projet après plusieurs semaines :

1. valide le binaire avec le smoketest,
2. relis le lifecycle modèle,
3. seulement ensuite ouvre la référence API détaillée.

## 2) Utiliser le framework

- Concepts essentiels : [docs/02-User-Guide/01-Core-Concepts.md](User-Guide-01-Core-Concepts)
- Workflow modèle (create/build/allocate/forward/backward) : [docs/02-User-Guide/02-Model-Lifecycle.md](User-Guide-02-Model-Lifecycle)
- Données & datasets : [docs/02-User-Guide/03-Data.md](User-Guide-03-Data)
- Entraînement : [docs/02-User-Guide/04-Training.md](User-Guide-04-Training)
- Inférence : [docs/02-User-Guide/05-Inference.md](User-Guide-05-Inference)
- Scripting Lua (args, globals) : [docs/02-User-Guide/06-Lua-Scripting.md](User-Guide-06-Lua-Scripting)
- Tokenizer & ConditioningEncoder : [docs/02-User-Guide/07-Tokenizer-Encoder.md](User-Guide-07-Tokenizer-Encoder)
- Checkpoints / reprise : [docs/02-User-Guide/08-Checkpoints.md](User-Guide-08-Checkpoints)
- Analyse d’un artefact modèle sur disque (SafeTensors / RawFolder / DebugJson) : [docs/02-User-Guide/08-Checkpoints.md](User-Guide-08-Checkpoints)
- Mémoire (Allocator, MemoryGuard) : [docs/02-User-Guide/09-Memory.md](User-Guide-09-Memory)
- Scripts d’exemples : [docs/02-User-Guide/10-Examples.md](User-Guide-10-Examples)
- **Config-driven scripting** (`--conf` mode, workflows, automation) : [docs/02-User-Guide/08-Config-Driven-Scripting.md](User-Guide-08-Config-Driven-Scripting)
- Scripts d'exemples : [docs/02-User-Guide/10-Examples.md](User-Guide-10-Examples)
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
- `Mimir.IO` (I/O images) : [docs/03-API-Reference/21-IO.md](API-Reference-21-IO)
- Variables d'environnement (`MIMIR_*`) : [docs/03-API-Reference/22-Environment-Variables.md](API-Reference-22-Environment-Variables)
- Globals & aliases : [docs/03-API-Reference/19-Globals.md](API-Reference-19-Globals)
- Mapping Lua ↔ C++ (sommaire) : [docs/03-API-Reference/20-Lua-API-Cpp-Mapping.md](API-Reference-20-Lua-API-Cpp-Mapping)

## 🆕 Nouveautés de la série 3.0 (résumé)

| Quoi | Où |
| --- | --- |
| Nouveau module `Mimir.IO` (lecture image RGB u8) | [03-API-Reference/21-IO.md](API-Reference-21-IO) |
| `Mimir.Model.create_from_config(full_cfg)` | [03-API-Reference/10-Model.md](API-Reference-10-Model) |
| `Mimir.Model.dtype()` / dtype setter | [03-API-Reference/10-Model.md](API-Reference-10-Model) |
| Alias `Mimir.model` (lowercase) | [03-API-Reference/19-Globals.md](API-Reference-19-Globals) |
| Helpers PonyXL-DDPM (train/val/viz/text2img/vae_scale) | [03-API-Reference/20-Lua-API-Cpp-Mapping.md](API-Reference-20-Lua-API-Cpp-Mapping) |
| Nouveaux templates : `template_pipeline_only.lua` + `template_pipeline_args.lua` | [scripts/README.md](https://github.com/brit45/mimir-framework/blob/develop/scripts/README.md) |
| pipeline_api.lua : dtype robuste (Mimir.model / Mimir.Model) | [scripts/README.md](https://github.com/brit45/mimir-framework/blob/develop/scripts/README.md) |
| Détection hardware au démarrage (AVX2/FMA/F16C/BMI2 + CUDA/ROCm) | `bin/mimir --help` |

Pour éviter les confusions avec l’ancienne doc : certains paragraphes parlent encore de fonctionnalités “nouvelles en v3.0”. Lis cela comme “introduit dans la branche 3.x, toujours valable sur la version courante”, et non comme une indication que la version courante serait restée sur la première release de cette branche.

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
- Tokenizer / ConditioningEncoder (implémentation) : [docs/04-Architecture-Internals/16-Tokenizer-Encoder-Internals.md](Architecture-Internals-16-Tokenizer-Encoder-Internals)
- Bindings Lua (implémentation) : [docs/04-Architecture-Internals/17-Lua-Bindings-Internals.md](Architecture-Internals-17-Lua-Bindings-Internals)
- RuntimeAllocator / scratchpads : [docs/04-Architecture-Internals/18-RuntimeAllocator-And-Scratchpads.md](Architecture-Internals-18-RuntimeAllocator-And-Scratchpads)
- Registre modèles / builders : [docs/04-Architecture-Internals/19-Models-Registry-And-Builders.md](Architecture-Internals-19-Models-Registry-And-Builders)
- CLI / entry points : [docs/04-Architecture-Internals/20-CLI-EntryPoints.md](Architecture-Internals-20-CLI-EntryPoints)

## 5) Performance

- Performance & tuning CPU : [docs/05-Advanced/01-Performance.md](Advanced-01-Performance)
- Debug & stabilité numérique : [docs/05-Advanced/02-Debugging.md](Advanced-02-Debugging)
- Analyse modèle (outil `analyze_model.lua`, graphe Mermaid Markdown) : [docs/05-Advanced/02-Debugging.md](Advanced-02-Debugging)
- LLM (état / manque / roadmap) : [docs/05-Advanced/03-LLM-Readiness.md](Advanced-03-LLM-Readiness)
- Carte du code source (C/C++, fichier par fichier) : [docs/05-Advanced/04-Source-Code-Map.md](Advanced-04-Source-Code-Map)

## 6) Contribution

- Contribuer : [docs/06-Contributing/01-Contributing.md](Contributing-01-Contributing)
- Ajouter une architecture + registre + script Lua + outils : [docs/06-Contributing/02-New-Architecture-And-Tools.md](Contributing-02-New-Architecture-And-Tools)
- Chapitre développeur complet (models, runtimes, features, scripting multi-langage) : [docs/06-Contributing/03-Extending-Models-Runtimes-And-Features.md](Contributing-03-Extending-Models-Runtimes-And-Features)
- Tutoriel pas-à-pas: ajouter une entrée Python (transposable Ruby/JS/Perl/Java/Rust) : [docs/06-Contributing/04-Tutorial-Add-Python-Scripting-Entry.md](Contributing-04-Tutorial-Add-Python-Scripting-Entry)

## 7) Devs (guide d'implémentation)

- Index développeur : [docs/07-Devs/00-INDEX.md](Devs-00-INDEX)
- Fonctionnement du framework : [docs/07-Devs/01-How-The-Framework-Works.md](Devs-01-How-The-Framework-Works)
- Construire un modèle (model.push + wiring C/C++) : [docs/07-Devs/02-Building-Models-And-Layers.md](Devs-02-Building-Models-And-Layers)
- Config + registre d'architectures : [docs/07-Devs/03-Config-And-Registry.md](Devs-03-Config-And-Registry)
- Modifier / ajouter un runtime : [docs/07-Devs/04-Runtime-Development.md](Devs-04-Runtime-Development)
- Contrat API scripting inter-langages : [docs/07-Devs/05-Scripting-System-Contract.md](Devs-05-Scripting-System-Contract)

## 8) Tuto

- Index tuto : [docs/08-Tuto/00-INDEX.md](Tuto-00-INDEX)
- Cours framework en 3 etapes (debutant -> etudiant -> avance) : [docs/08-Tuto/01-Cours-Framework-3-Etapes.md](Tuto-01-Cours-Framework-3-Etapes)

## Convention de noms

- `__input__` : entrée float par défaut (ou ids int selon l’archi)
- `text_ids` : entrée ids int pour les architectures NLP qui consomment un Embedding
- `x` : sortie float principale du modèle (convention dans les architectures)

## Où est la “vérité” ?

- Contrat API scripting (globals/aliases partagés) : [src/scriptings/ScriptingContext.hpp](https://github.com/brit45/mimir-framework/blob/develop/src/scriptings/ScriptingContext.hpp)
- API Lua exportée (implémentation) : [src/scriptings/Lua/luaScripting/LuaScripting.cpp](https://github.com/brit45/mimir-framework/blob/develop/src/scriptings/Lua/luaScripting/LuaScripting.cpp)
- Moteur et exécution des layers : [src/Model.cpp](https://github.com/brit45/mimir-framework/blob/develop/src/Model.cpp)
- Registre des architectures : [src/Models/Registry/ModelArchitectures.cpp](https://github.com/brit45/mimir-framework/blob/develop/src/Models/Registry/ModelArchitectures.cpp)
- Tokenizer/ConditioningEncoder : [src/Tokenizer.cpp](https://github.com/brit45/mimir-framework/blob/develop/src/Tokenizer.cpp), [src/Encoder.cpp](https://github.com/brit45/mimir-framework/blob/develop/src/Encoder.cpp)
